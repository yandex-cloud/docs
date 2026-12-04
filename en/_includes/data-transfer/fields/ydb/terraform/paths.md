`paths`: List of paths to the {{ ydb-name }} tables or directories to transfer.

   Table and directory names must meet the ID naming rules in {{ ydb-short-name }}. Double quote escaping is not required. The `/` character is used as a path delimiter. For more information, see [this {{ ydb-short-name }} guide]({{ ydb.docs }}/concepts/connect#database).

   For {{ dt-type-copy }} type transfers, you can specify individual tables, directories, or leave the field empty (in which case all database objects will be transferred). Important: the list of tables to transfer is fixed at the moment copying begins, regardless of whether certain directories are specified or everything is selected. Tables created during the copy process will not be transferred.

   For {{ dt-type-repl }} and {{ dt-type-copy-repl }} type transfers, it is **prohibited** to specify directories or an empty path (for transferring the entire database). For replication to work correctly, you must **explicitly list** the paths to the specific tables. Beyond that, adding new objects during active replication is not supported: although the transfer will include the new object in the `DataObjects` list and copy it, a changefeed will not be created for it, and replication will not start.
