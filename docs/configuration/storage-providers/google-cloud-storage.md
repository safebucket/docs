# Google Cloud Storage

[Google Cloud Storage](https://cloud.google.com/storage) offers global object
storage with strong consistency and integration with other GCP services.

## Prerequisites

1. **GCP Project** with Storage API enabled
2. **Service Account** with Storage permissions
3. **Storage Bucket** created in your preferred region
4. **Pub/Sub Topic and Subscription** for event notifications

## Service Account Permissions

Create a service account with these roles:

- `Storage Admin` (or a custom role with `storage.objects.*`,
  `storage.buckets.get`, and `storage.buckets.update`)
- `Pub/Sub Editor` (for event notifications)

`storage.buckets.get` and `storage.buckets.update` are needed so Safebucket can
ensure a 1-day abort-incomplete-multipart-upload lifecycle rule exists on the
bucket at startup (existing rules are preserved, and startup fails if this step
is denied). Any `trash/` lifecycle rule from an older version can be removed.

## Configuration

### GCP Credentials

Safebucket uses
[Application Default Credentials (ADC)](https://cloud.google.com/docs/authentication/application-default-credentials).
You can authenticate using any supported method:

- `GOOGLE_APPLICATION_CREDENTIALS` environment variable pointing to a service
  account key file
- User credentials via `gcloud auth application-default login`
- Attached service account (GKE, Cloud Run, Compute Engine)

See the
[ADC documentation](https://cloud.google.com/docs/authentication/application-default-credentials)
for all supported methods.

### Environment Variables

```bash
# Storage configuration
STORAGE__TYPE=gcp
STORAGE__GCP__BUCKET_NAME=safebucket-gcp
STORAGE__GCP__PROJECT_ID=your-project-id
STORAGE__GCP__TOPIC_NAME=safebucket-bucket-events
STORAGE__GCP__SUBSCRIPTION_NAME=safebucket-bucket-events-sub
STORAGE__GCP__EXTERNAL_ENDPOINT=https://files.example.com # Optional, CDN or custom domain

# GCP credentials (or use any ADC method above)
GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account.json

# Events configuration
EVENTS__TYPE=gcp
EVENTS__GCP__PROJECT_ID=your-project-id
EVENTS__GCP__TOPIC_NAME=safebucket-notifications
EVENTS__GCP__SUBSCRIPTION_NAME=safebucket-notifications-sub
```

### YAML Configuration

```yaml
storage:
  type: gcp
  gcp:
    bucket_name: safebucket-gcp
    project_id: your-project-id
    topic_name: safebucket-bucket-events
    subscription_name: safebucket-bucket-events-sub
    external_endpoint: https://files.example.com # Optional

events:
  type: gcp
  gcp:
    project_id: your-project-id
    topic_name: safebucket-notifications
    subscription_name: safebucket-notifications-sub
```

## CORS

```json
[
  {
    "origin": ["http://localhost:3000"],
    "method": ["GET", "HEAD", "PUT", "DELETE"],
    "responseHeader": [
      "Content-Type",
      "x-goog-content-length-range",
      "x-goog-meta-bucket-id",
      "x-goog-meta-file-id",
      "x-goog-meta-version-id",
      "x-goog-meta-user-id",
      "x-goog-meta-share-id",
      "ETag"
    ],
    "maxAgeSeconds": 3600
  }
]
```

:::warning[Upgrading from v0.8.x]
Uploads now send the `x-goog-meta-version-id` header. Add it to
`responseHeader` on existing buckets, or browser uploads will fail CORS
preflight.
:::

Apply it to the bucket:

```bash
gcloud storage buckets update gs://safebucket-gcp --cors-file=cors.json

# Verify
gcloud storage buckets describe gs://safebucket-gcp --format="default(cors_config)"
```

Replace `origin` with your actual app URL(s).

:::note

Unlike S3, `responseHeader` does not accept a `*` wildcard, so every custom
header the browser sends must be listed explicitly. The `x-goog-meta-*` entries
carry upload metadata and `x-goog-content-length-range` enforces the upload
size; both are sent by the browser and must be allowed.

:::

## GCS Event Notifications Setup

1. **Create Pub/Sub Topic and Subscription**:

   ```bash
   # Create topic
   gcloud pubsub topics create safebucket-bucket-events

   # Create subscription
   gcloud pubsub subscriptions create safebucket-bucket-events-sub \
     --topic=safebucket-bucket-events
   ```

2. **Configure Bucket Notifications**:

   ```bash
   gsutil notification create -t safebucket-bucket-events \
     -f json -e OBJECT_FINALIZE gs://safebucket-gcp
   ```

   Only `OBJECT_FINALIZE` events are used. Delete events from older
   configurations are ignored and can be dropped by recreating the
   notification with `-e OBJECT_FINALIZE`.

3. **Create Service Account and Download Key**:

   ```bash
   # Create service account
   gcloud iam service-accounts create safebucket-storage

   # Add roles
   gcloud projects add-iam-policy-binding your-project-id \
     --member="serviceAccount:safebucket-storage@your-project-id.iam.gserviceaccount.com" \
     --role="roles/storage.admin"

   # Download key
   gcloud iam service-accounts keys create gcs-key.json \
     --iam-account=safebucket-storage@your-project-id.iam.gserviceaccount.com
   ```
