---
title: Restoring OpenSearch from a snapshot
description: Follow this guide to restore an OpenSearch database from a snapshot.
noIndex: true
alternate:
  - href: en/managed-opensearch/operations/cluster-outbound-backups.md
    type: text/markdown
    title: Markdown version
---

# Restoring a database from a snapshot


## Getting started {before-you-begin}

If you are copying an unencrypted repository directly from the source bucket, proceed to step 1 in [Restoring a database](#restore). If the backup was exported via `backup-exporter`, complete the preliminary steps below, as `backup-exporter` payloads are encrypted using `rclone crypt`. OpenSearch cannot read encrypted repositories natively; you must first extract the keys and decrypt the repository.

### Reading the configuration file

In the root of the cluster export, find the `__migration__/` folder. Download the `config-<timestamp>.json` file for the relevant successful export job:

```bash
rclone lsf export-s3:export-bucket/cluster-id/__migration__/
rclone copyto export-s3:export-bucket/cluster-id/__migration__/config-<timestamp>.json ./export-config.json
jq '.opensearch | {encryption, repository, key_archive}' export-config.json
```

Here, `export-s3` is a configured `s3`-type rclone remote with access to the export bucket. If an additional prefix was specified during export, prepend it to `cluster-id/`.

If `opensearch.encryption` is set to `rclone-crypt`, continue following the instructions. If metadata is missing and the export method is unknown, verify it with the party that performed the export before connecting the repository.

### Getting keys

`opensearch.key_archive` has the archive name (`file`), Lockbox secret ID (`kek_secret_id`), and the secret version (`kek_version_id`). Use the archive from the same config. Do not use a random archive from the folder.

```bash
umask 077
KEY_ARCHIVE=$(jq -er '.opensearch.key_archive.file' export-config.json)
REPOSITORY=$(jq -er '.opensearch.repository' export-config.json)
rclone copyto "export-s3:export-bucket/cluster-id/__migration__/${KEY_ARCHIVE}" "./${KEY_ARCHIVE}"
mkdir -p keys
7z x "./${KEY_ARCHIVE}" -o./keys
chmod 600 keys/opensearch-crypt.json
```

When prompted by 7-Zip, enter the password from the specified Lockbox secret version. The archive has `opensearch-crypt.json` with crypt settings and `password` and `password2` values you will need to decrypt the repo.

### Configuring rclone crypt

1. Run `rclone config` and create remote `export-crypt`:

   | Parameter                  | Value                                                   |
   |---------------------------|------------------------------------------------------------|
   | Type                       | `crypt`                                                    |
   | remote                    | `export-s3:export-bucket/cluster-id/`                      |
   | filename_encryption       | `off`                                                      |
   | directory_name_encryption | `false`                                                    |
   | password                  | Exact `password` value from `keys/opensearch-crypt.json` |
   | password2                 | Exact `password2` value from `keys/opensearch-crypt.json`               |

   For each password, choose to enter a custom value rather than generating a new one. The interactive `rclone config` automatically converts passwords for writing to the configuration file. If you populate `rclone.conf` manually, you need to first process the plaintext values from the JSON file using `rclone obscure`.

   Provide the password without a trailing newline, for example, by using `printf '%s'`. In older versions of rclone, a newline character can be included as part of the password.

1. Verify read access via the `crypt` remote:

   ```basb
   rclone lsf "export-crypt:${REPOSITORY}/"
   rclone copyto "export-crypt:${REPOSITORY}/index.latest" ./index.latest
   ```

   Through the `crypt` remote, file names appear without the appended `.bin` suffix, and file content is decrypted on read.

### Decrypting a repository

1. Configure an s3 remote named `restore-s3` for the bucket the target OpenSearch cluster will read from. Then copy the repository to a separate empty location, ensuring you do not overwrite the encrypted export:

   ```bash
   rclone copy "export-crypt:${REPOSITORY}/" \
     "restore-s3:restore-bucket/${REPOSITORY}/" --progress
   
   rclone check "export-crypt:${REPOSITORY}/" \
     "restore-s3:restore-bucket/${REPOSITORY}/" --download --one-way
   ```

1. Copy the selected repository without `__migration__/`. After a successful verification, you will see the `restore-bucket/${REPOSITORY}/` folder containing snapshot repository files that OpenSearch can read.

After decryption, proceed to [Restoring a database](#restore). At step 2, specify the bucket containing the **decrypted files** and the matching `base_path`; in the commands above, these are `restore-bucket` and `REPOSITORY`.

The primary database recovery workflow requires `backups-safe/`. If the export metadata specifies `backups/`, you need to separately verify whether external restoration from the available snapshots is supported.

### Cloning backups-safe/

{% note warning %}

Perform this step only if you are copying an unencrypted repository directly from the source bucket.

{% endnote %}

Clone the `backups-safe/` folder from the bucket using **rclone**. You do not need to copy the entire bucket. Here is an example:

```bash
rclone --config rclone.conf copy --no-check-certificate --progress --s3-upload-concurrency 50 source:yandexcloud-dbaas-<cid>/backups-safe destination:<target-s3-bucket>/backups-safe
```

## Restoring a database {#restore}

1. Create an OpenSearch cluster running the latest version in the external cloud.

   Below, we will be using [{{ OS }} public API]({{ os.docs }}/api-reference/index/) as an example.

1. [Create]({{ os.docs }}/api-reference/snapshots/create-repository/#s3-repository) a new S3 repository and provide the connection parameters for `<target-s3-bucket>` in your request.

   **Important**: `base_path` must equal `backups-safe`.

   Further on, we will deem the new repo to be named `yc-automatic-backups-safe`.

1. [Get]({{ os.docs }}/api-reference/snapshots/get-snapshot/) the ID of the latest snapshot: 

   ```bash
   curl --user ... https://new.opensearch.host:9200/_snapshot/yc-automatic-backups-safe/_latest
   ```

   Response example:

   ```json
   {
       "snapshots": [
           {
               "snapshot": "yc-automatic-backups-safe-2026-10-12-13:37-abcdef",
               "uuid": "gkp3q-9TQg2RVVRSaix_Gw",
               "version_id": 136408427,
               "version": "2.19.6",
               ...
               "state": "SUCCESS",
               ...
           }
       ]
   }
   ```

1. Verify that your OpenSearch cluster version is equal or greater than the cluster version from the snapshot using the following request:

   ```bash
   curl --user ... https://new.opensearch.host:9200/:
   ```

   Response example:

   ```json
   {
       "name": "...",
       "cluster_name": "...",
       "cluster_uuid": "...",
       "version": {
           "distribution": "opensearch",
           "number": "2.19.6",
           ...
       },
       "tagline": "The OpenSearch Project: https://opensearch.org/"
   }
   ```

1. If you have the ISM plugin installed, disable it:

   ```bash
   curl --user ... "https://new.opensearch.host:9200/_cluster/settings" -X PUT --data-binary '{"persistent": {"plugins.index_state_management.enabled": false}}'
   ```

   If you do not have it, proceed to the next step.

1. [Restore]({{ os.docs }}/api-reference/snapshots/restore-snapshot/) everything from the snapshot you found, except state and `.opendistro-ism-config`:

   ```bash
   curl --user ... "https://new.opensearch.host:9200/_snapshot/yc-automatic-backups-safe/yc-automatic-backups-safe-2026-10-12-13:37-abcdef/_restore?wait_for_completion=true" -X POST --data-binary '{"include_global_state": false, "indices": "*,-.opendistro-ism-config"}'
   ```

1. Restore `.opendistro-ism-config`:

   ```bash
   curl --user ... "https://new.opensearch.host:9200/_snapshot/yc-automatic-backups-safe/yc-automatic-backups-safe-2026-10-12-13:37-abcdef/_restore?wait_for_completion=true" -X POST --data-binary '{"include_global_state": false, "indices": ".opendistro-ism-config"}'
   ```

1. Restore state:

   ```bash
   curl --user ... "https://new.opensearch.host:9200/_snapshot/yc-automatic-backups-safe/yc-automatic-backups-safe-2026-10-12-13:37-abcdef/_restore?wait_for_completion=true" -X POST --data-binary '{"include_global_state": true}'
   ```

You are done restoring the cluster.

Once restoration is complete, verify cluster health and confirm that all data has been restored. If you had the ISM plugin, you may want to review its settings and re-enable it if they are appropriate. To do so, run the command from substep 4, replacing `{"plugins.index_state_management.enabled": false}` with `{"plugins.index_state_management.enabled": true}`.

