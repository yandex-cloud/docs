To decrypt the backup encryption key:

1. Download the `nacl-key-*.7z` file from the bucket, which is specified in `clickhouse.key_archive.file` of the configuration JSON file in the `__migration__/` folder.
1. Open the archive and enter the key you previously received via the backup request form. If you did not save this key, you will need to request a new backup export. To extract the archive, use a utility compatible with your OS:

   * Windows: 7-Zip.
   * macOS: Keka.
   * Run the `7z x nacl-key-*.7z` command. Enter the password when prompted by 7z.

1. Use the key obtained from the archive to decrypt your backup.