---
title: '[Restoring data from a {{ mch-full-name }} cluster''s `ch-backup`](../managed-spqr/operations/cluster-backups.md#restore)'
description: Follow this guide to restore data from a {{ mch-name }} cluster's `ch-backup` on your server.
noIndex: true
alternate:
  - href: en/managed-clickhouse/operations/cluster-outbound-backups.md
    type: text/markdown
    title: Markdown version
---

# Restoring data from a `ch-backup`

If you have the {{ mch-name }} cluster's backup dump, you can restore the data on your {{ CH }} server. For that, you will require the [ch-backup](https://github.com/yandex/ch-backup) utility and access to S3-compatible storage with backups.

## Transmitted data {#data}

#|
|| **Resource** | **Content**: ||
|| Backup folder | Subfolders, each of which matches one backup and has its name. Inside are the following files: `backup_light_struct.json` with open metadata and `backup_struct.json` with encrypted full metadata, `metadata/` folders with database and table schemas, `data/` with table data chunks, and `access_control/` with users and roles. ||
|#

Backups are deduplicated: if a data chunk has not changed, a new backup references it in one of the previous backups. To restore, save the entire dump, including the previous backups which the selected one references.

## Getting started {#before-you-begin}

To complete this guide, you will need the following:

* A server with {{ CH }} of the same version as in the original cluster or higher. You can find out the original cluster's version in the [backup metadata](#inspect-backup). The featured examples of installation commands are for Ubuntu and Debian.
* Python 3.10 or higher to install `ch-backup`. Run `ch-backup` on the same server as {{ CH }}: the utility writes data chunks directly to the server's data folder.
* Bucket in S3-compatible storage, e.g., in {{ objstorage-name }} or local MinIO. `ch-backup` only reads backups from S3, and restore directly from the local folder is not supported.
* Credentials with the permission to read the bucket. If you upload the export into the bucket, you will also require write permissions.
* Backup encryption key. It differs from a static access key for a bucket.
* Free disk space with a margin for the restored data. Look at the `size` value in the `ch-backup list -v` command output at the [access check](#check-access) stage.

To work with metadata, install `jq`:

```bash
sudo apt install -y jq
```

To upload files to the bucket, install and configure the [AWS CLI](../../storage/tools/aws-cli.md) for the selected S3-compatible storage.

{% include [key](../../_includes/mdb/decrypt-key.md) %}

## Restoring data {#restore}

### 1. Check your export {#inspect-backup}

In the examples below, `/data/ch-dump` is a local folder with the backup export. Find the open metadata files in it:

```bash
find /data/ch-dump -name backup_light_struct.json
```

Result example:

```text
/data/ch-dump/ch_backup/c9qabcdefgh/shard1/b1/backup_light_struct.json
/data/ch-dump/ch_backup/c9qabcdefgh/shard1/b2/backup_light_struct.json
```

The folder with the backup subfolders is the backup root. In our example, this is `ch_backup/c9qabcdefgh/shard1`. You will need this path when [configuring `ch-backup`](#configure-ch-backup).

If there are multiple roots, e.g., `shard1` and `shard2`, restore each shard individually. For more information, see [Restoring a sharded cluster](#sharded-cluster).

If the export is already in the bucket, find out the backup root based on the object structure in the bucket. Download the `backup_light_struct.json` file of the selected backup to check its contents.

Look at the selected backup's metadata. If you downloaded the file from the bucket, provide the path to the file. The encryption key is not required for the check:

```bash
jq -c '{name: .meta.name, state: .meta.state, ch_version: .meta.ch_version, start_time: .meta.start_time, s3_disks: .cloud_storage.disks}' \
  /data/ch-dump/<backup_root>/<backup_name>/backup_light_struct.json
```

Result example:

```json
{"name":"b2","state":"created","ch_version":"25.3.6.56","start_time":"2026-10-12 01:58:21.547967 +0000","s3_disks":[]}
```

Check the fields:

* `state`: Should have the `created` value. A different value means that the backup is not complete.
* `ch_version`: The original cluster's {{ CH }} version.
* `s3_disks`: If the list is not empty, the original cluster used hybrid storage. Restoring cold data will also require a copy of the cold storage bucket. For more information, see [Restoring hybrid storage data](#hybrid-storage).

### 2. Upload the export to S3 {#upload-backup}

If the export is already in a bucket you have access to, proceed to [install {{ CH }}](#install-clickhouse).

Upload the entire export to an S3-compatible bucket while saving the folder structure. You can set a random prefix inside the bucket. Example for {{ objstorage-name }}:

```bash
aws s3 mb s3://<bucket_name> --endpoint-url https://{{ s3-storage-host }}
aws s3 sync /data/ch-dump s3://<bucket_name>/<prefix> --endpoint-url https://{{ s3-storage-host }}
```

If the bucket has already been created, run only the `aws s3 sync` command. For a different S3-compatible storage, set its endpoint in the `--endpoint-url` parameter.

### 3. Install {{ CH }} {#install-clickhouse}

Enable the [official {{ CH }} repository](https://clickhouse.com/docs/install) and install the version from the `ch_version` field or a higher one:

```bash
sudo apt install -y clickhouse-server=<version> clickhouse-client=<version> clickhouse-common-static=<version>
sudo systemctl start clickhouse-server
clickhouse-client -q "SELECT version()"
```

Use an empty server: it must not have user databases with names identical to those in the backup.

If you set the `default` user's password during installation, provide it via `clickhouse-client` when connecting and specify it in the [`ch-backup` configuration](#configure-ch-backup).

### 4. Install `ch-backup` {#install-ch-backup}

Build `ch-backup` from the current `main` branch of the [repository](https://github.com/yandex/ch-backup):

```bash
sudo apt install -y curl git make python3-venv
curl -LsSf https://astral.sh/uv/install.sh | sh
. "$HOME/.local/bin/env"

git clone https://github.com/yandex/ch-backup.git
cd ch-backup
make build

sudo python3 -m venv /opt/ch-backup
sudo /opt/ch-backup/bin/pip install dist/ch_backup-*.whl
sudo ln -s /opt/ch-backup/bin/ch-backup /usr/local/bin/ch-backup
ch-backup --help
```

The build employs `uv`. The `make build` command creates the `dist/ch_backup-<version>-py3-none-any.whl` packet that is installed in the Python virtual environment.

In older `ch-backup` versions, references to deduplicated data chunks contained a complete path. Such references may stop working after updating the backup root.

### 5. Configure `ch-backup` {#configure-ch-backup}

Create the configuration folder:

```bash
sudo mkdir -p /etc/yandex/ch-backup
```

Create the `ch-backup.conf` file in it that the utility reads by default:

```yaml
clickhouse:
  host: localhost
  # clickhouse_user: default
  # clickhouse_password: '<user_password>'

backup:
  path_root: <prefix>/<backup_root>

encryption:
  type: nacl
  key: '<encryption_key>'

storage:
  type: s3
  credentials:
    endpoint_url: https://{{ s3-storage-host }}
    bucket: <bucket_name>
    access_key_id: <static_key_ID>
    secret_access_key: '<secret_key>'
  boto_config:
    region_name: {{ region-id }}
    addressing_style: path
```

Where:

* `clickhouse.host`: Address of the local {{ CH }} server. If you need a password for connecting, uncomment `clickhouse_user` and `clickhouse_password` and specify your credentials.
* `backup.path_root`: Path inside the bucket to the folder containing the backup subfolders, without a bucket name or a specific backup's name, e.g., `from-yc/ch_backup/c9qabcdefgh/shard1`. If the export is in the bucket root, do not add a prefix.
* `encryption.key`: Contents of the encryption key file. The key must amount to exactly 32 bytes. Do not add spaces or a line advance from the end of the file. The inverted commas in the example pertain to the YAML syntax and are not part of the key value.
* `storage.credentials`: Endpoint, bucket name, and the credentials to access it. The example features the {{ objstorage-name }} endpoint; for a different storage, replace it.
* `storage.boto_config.region_name`: Region of the S3-compatible storage.
* `storage.boto_config.addressing_style: path`: Addressing style compatible with MinIO and the majority of S3-compatible storages.

Restrict access to the configuration file:

```bash
sudo chmod 600 /etc/yandex/ch-backup/ch-backup.conf
```

### 6. Check the access and encryption key {#check-access}

Get a list of backups:

```bash
sudo ch-backup list -v
```

Result example:

```text
name    state    start_time                        end_time                             size    real_size  ch_version
------  -------  --------------------------------  --------------------------------  -------  -----------  ----------
b2      created  2026-10-12 01:58:21.547967 +0000  2026-10-12 01:58:23.914994 +0000  2149888       417792  25.3.6.56
b1      created  2026-10-12 01:58:16.744487 +0000  2026-10-12 01:58:19.526529 +0000  1732096      1732096  25.3.6.56
```

If the command returned a list, access to the bucket and `backup.path_root` are configured correctly. If `real_size` is less than `size`, some of the data chunks are in previous backups.

The `list` command reads open metadata and does not check the encryption key. To check decryption, run the following:

```bash
sudo ch-backup show <backup_name> | jq -r '.databases | keys[]'
```

The command should output a list of databases for the selected backup.

### 7. Restore the schemas and data {#restore}

If you run restore anew, e.g., after server cleanup, delete the state file of the previous restore.

```bash
sudo rm -f /tmp/ch_backup_restore_state.json
```

{% note warning %}

If the restore was interrupted and you want to resume it, save the `/tmp/ch_backup_restore_state.json` file. In this file, `ch-backup` marks already-restored data chunks. If the server has been cleared with the state file saved, the utility may skip missing data chunks and leave the tables empty.

{% endnote %}

Run restore.

```bash
sudo ch-backup restore <backup_name> --force-non-replicated
```

The `--force-non-replicated` parameter transforms `Replicated*MergeTree` tables into matching `*MergeTree` tables, and `Replicated` databases, into `Atomic` databases. This enables restoring data on a separate server without {{ ZK }} or {{ CK }}.

Additional parameters:

* `-d db1,db2`: Save only specified databases.
* `--exclude-databases db3`: Exclude the specified database from the restore.
* `--table-included-patterns 'db1.orders,db2.*'`: Restore only selected tables.
* `--skip-cloud-storage`: Skip cold data belonging to [hybrid storage](#hybrid-storage).
* `--keep-going`: Resume restore if the system could not restore some of the tables. Check for errors in the logs and whether the data is complete after the command runs.

The complete restore log is in the `/var/log/ch-backup/ch-backup.log` file.

### 8. Restore users and roles {#restore-access}

The standard `restore` command does not restore users or roles. Run it separately with the `--access` parameter:

```bash
sudo ch-backup restore <backup_name> --access
```

Users, roles, and access permissions created via SQL are restored together with password hashes. Existing passwords will still be valid. Users created with {{ mch-name }}, e.g., using the management console or API, do not end up in the backup. Create them anew.

After the restoration:

* Check the list of users with the `SHOW USERS` command and delete or block the original cluster's service users.
* Configure the `default` user's password and access to the server: `listen_host`, firewall, and TLS.

### 9. Check the data {#verify-data}

Get the list of restored tables:

```bash
clickhouse-client -q "SELECT database, name, engine FROM system.tables WHERE database NOT IN ('system', 'INFORMATION_SCHEMA', 'information_schema')"
```

Number of rows in the key tables:

```bash
clickhouse-client -q "SELECT count() FROM <DB_name>.<table_name>"
```

Run the application and test the application's performance.

`Distributed`-Engine tables saves references to the cluster from the original server's configuration (`remote_servers`). Configure your cluster on a new server or re-create tables based on your topology. If you do not need the tables, delete them. While the configuration is not finished, queries against such tables will result in an error.

## Restoring a sharded cluster {#sharded-cluster}

Each shard uses its own backup root. Restore each shard on a dedicated {{ CH }} server:

1. Install {{ CH }} and `ch-backup` on the server.
1. In the `backup.path_root` parameter, specify the backup root for the shard in question.
1. Repeat the steps from the [verification check](#check-access), [data restore](#restore-access), [user restore](#restore-access), and [result check](#verify-data).

As a result, you will get independent servers with data parts. You can combine these in a cluster using `Distributed` tables or transfer data to one server.

## Restoring data in hybrid storage {#hybrid-storage}

If the `s3_disks` field in a backup's open metadata is not empty, part of the original cluster was stored on an S3 disk. The backup export contains the metadata of these chunks, and this cold storage remains in a dedicated hybrid-storage bucket.

Without access to cold data, restore may result in a `Cloud storage source bucket must be set if backup has data on S3 disks` error.

To restore only data from local disks, use the `--skip-cloud-storage` parameter:

```bash
sudo ch-backup restore <backup_name> \
  --force-non-replicated \
  --skip-cloud-storage
```

{% note warning %}

When using `--skip-cloud-storage`, cold data is not restored. The result will be incomplete.

{% endnote %}

Restoring cold data will also require a copy of the cold storage bucket. Its location is set by the `--cloud-storage-source-bucket`, `--cloud-storage-source-path`, and `--cloud-storage-source-endpoint` parameters of the `ch-backup restore` command.

### 1. Check the {{ CH }} dump and restore {#inspect-backup-hybrid-storage}

* The SHA256 hash of the decrypted objects matches that of the manifest.
* Data and user restore, reading of the table and `CHECK TABLE` completed successfully.
* The source dump has not changed.

Dump structure:

```text
<dump_root>/                               # Dump directory or its prefix in S3
├── ch_backup/<cluster_ID>/<shard>/     # The primary copy and dependencies required for restore
│   └── <backup_name>/...                 # Backup files in ch-backup format
├── cloud_storage/<export_id>/                   # Cold data of the selected dump
│   └── <source_object_key>                  # The contents are encrypted and the source object key saved
└── __migration__/                              # Service files for verification and restore
    ├── config-*.json                           # Dump parameters and paths to the service files
    ├── nacl-key-*.7z                           # An archive with nacl_key.txt, the base copy key. It is protected by the export password.
    ├── cloud-manifest-*.json.crypt              # Encrypted manifest: the primary copy, restore parameters, and a link to the checksum file
    ├── cold-checksums-*.sha256.crypt            # Encrypted list of source keys and the SHA-256 hashes of the decrypted cold objects
    └── READY-*.json                            # A marker that the dump has completed, its ID, and the SHA-256 hash of the decrypted manifest
```

### 2. Download the configuration and READY {#download-config}

Download `config-*.json` from `__migration__/` as `export.json`. Save the file at the `cloud_storage_export.ready` path relative to the dump root as `READY.json`. Take the endpoint, bucket, dump root, and keys for reading S3 from the dump parameters. 

### 3. Check the READY {#check-ready}

The exporter will create the `READY` file after copying and verifying the data. Make sure the downloaded `READY.json` belongs to the same dump as `export.json`:

```jql
jq -e \
  --arg id "$(jq -er '.cloud_storage_export.export_id' export.json)" \
  '.export_id == $id' READY.json
```

Expected result: `true`.

If the `READY` file is missing, the command failed with an error, or returned _false_, do not proceed with the restore. Verify that you downloaded `READY` from the path in `cloud_storage_export.ready` of the selected `export.json` file.

### 4. Set up `rclone` {#setup-rclone}

1. Create a separate working bucket and get keys for reading and writing. Get the password from the person who performed the export, and the salt from `cloud_storage_export.crypt.salt` in `export.json`.
1. Create `export` S3 connections to the dump and `working` to the working S3, then `exported-cold` and `exported-manifest` crypt connections.
1. Configure the connections:

   ```bash
   rclone --config ./restore.conf config
   ```
   
   1. In the `remote` field, specify the following values:

      ```
      exported-cold:     export:<bucket>/<dump_root>/<cloud_storage_export.prefix>
      exported-manifest: export:<bucket>/<dump_root>/__migration__/
      ```

   1. For both crypt connections, specify:

      * `password`: Export password.
      * `password2`: Salt from `export.json`.
      * `filename_encryption=off`.
      * `directory_name_encryption=false`.
      * `suffix=none`.

   Set the password and salt via `rclone config`. When it prompts for them, select `y` and enter the value manually.

### 5. Decrypt and verify the manifest {#check-manifest}

For decryption, use the path from `cloud_storage_export.manifest` in `export.json`. The expected sha256 is from `manifest_sha256` in `READY.json`.

```jql
MANIFEST_NAME="$(jq -er \
  '.cloud_storage_export.manifest | sub("^__migration__/"; "")' \
  export.json)"

rclone --config ./restore.conf copyto \
  "exported-manifest:$MANIFEST_NAME" ./manifest.json

jq -r '.manifest_sha256 + "  manifest.json"' READY.json \
  | sha256sum --check -
```

Expected result: `manifest.json: OK`.

### 6. Copy the cold data to the working bucket from step 4 and verify the keys and sha256 {#copy-data}

Copy the data to the bucket root so that the source keys are preserved. The objects' keys and sha256 are in a dedicated encrypted file. The path to the file is specified in the manifest's `cold_checksum.path`.

Download the file and verify its sha256 against the value in `cold_checksum.sha256`. Then copy and verify the cold data:

```jql
CHECKSUM_NAME="$(jq -er \
  '.cold_checksum.path | sub("^__migration__/"; "")' manifest.json)"

rclone --config ./restore.conf copyto \
  "exported-manifest:$CHECKSUM_NAME" ./cold.sha256

jq -r '.cold_checksum.sha256 + "  cold.sha256"' manifest.json \
  | sha256sum --check -

rclone --config ./restore.conf copy \
  exported-cold: 'working:<working_bucket>/'

rclone --config ./restore.conf checksum \
  sha256 cold.sha256 'working:<working_bucket>/' \
  --download --one-way
```

The verification must complete with no discrepancies. If any command fails, stop the restore.

### 7. Run `ch-backup` restore {#restore-ch-backup}

1. Prepare the server:

   ```jql
   jq '.shards[] | {shard, backup_id, cold_disks, cold_prefix}' manifest.json
   ```

   Take the backup ID, the names of the S3 disks, and the prefix of the required shard from `manifest.json`.

1. Configure the S3 disks from `cold_disks`, the table retention policies, and access to the working S3. To do this, unpack the `clickhouse.key_archive.file` archive specified in the `__migration__/` folder's `export.json`. The archive will contain a `nacl_key.txt` file. Specify its contents in the `encryption.key` parameter of the `ch-backup` configuration.
1. Provide the endpoint and bucket from step 4, and the path from the required shard's `cold_prefix` to the command:

   ```bash
   sudo ch-backup restore '<backup_id>' \
   --force-non-replicated \
   --cloud-storage-source-endpoint '<working_endpoint>' \
   --cloud-storage-source-bucket '<working_bucket>' \
   --cloud-storage-source-path '<cold_prefix>'
   ```

   The `--force-non-replicated` parameter is used for a standalone server without {{ ZK }} or {{ CH }} Keeper. The `backup.path_root` and the restore order for the base copy and users remain the same.

If any check fails, stop the restore.

## Troubleshooting {#troubleshooting}

#|
|| **Issue** | **What to check** ||
|| The `list` command returns an empty list. | Check the bucket and `backup.path_root`. The path must point to a folder containing the backup subfolders. ||
|| `The key must be exactly 32 bytes long` | Check the encryption key length. The value must contain no additional spaces, inverted commas, or line advance from the end of the file. ||
|| `Failed to download backup metadata .../backup_struct.json` | Check the encryption key: an error may mean that the system failed to decrypt full metadata. Also, check whether the presence of the file and access to it. ||
|| `Connection refused` when connecting to port `8123`. | Check the `clickhouse.host` value and make sure the {{ CH }} server is running. ||
|| `Restore requires {{ ZK }} or {{ CK }} because we have replicated tables` | To restore to a dedicated server without a coordination service, add the `--force-non-replicated` parameter. ||
|#

{% include [clickhouse-disclaimer](../../_includes/clickhouse-disclaimer.md) %}
