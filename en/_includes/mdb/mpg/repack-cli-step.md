Run this command:

```bash
yc managed-postgresql repack launch \
  --cluster-name <cluster_name> \
  --database <DB_name> \
  --type <object_type> \
  --target '<schema_1>.<object_name_1>','<object_name_2>',...,'<object_name_n>' \
  --target '<schema_2>.<object_name_1>','<object_name_2>',...,'<object_name_m>'
```

Where:

* `--cluster-name`: {{ mpg-full-name }} cluster name.

    Instead of the cluster name, you can provide its ID in the `--cluster-id` parameter.

    You can get the cluster name and ID with the [list of clusters in the folder](../../../managed-postgresql/operations/cluster-list.md#list-clusters).
* `--database`: Name of the database that has target objects.
* `--type`: Type of objects to repack. You can only provide objects of the same type in a single command. The possible values are as follows:

    * `table`: Table.
    * `index`: Index.
* `--target`: List of objects in `<schema>.<object_name>` format. You can provide multiple objects, comma-separated.

    To provide all schema objects, use `*`. Here is an example: `public.*`.

    You can specify multiple targets in a single YC CLI command.

{% cut "Example command" %}

```bash
yc managed-postgresql repack launch \
  --cluster-id c9qbr99vea28******** \
  --database db1 \
  --type table \
  --target 'public.products','customers','employees'
```

Result:

```text
running:
  cluster_id: c9qbr99vea28********
  start_time: "2026-10-21T19:08:45Z"
  spec:
    type: REPACK_TYPE_TABLE
    dbname: db1
    targets:
      - schema: public
        name: products,customers,employees
  launch_id: 68d917ca-ebc1-4725-84c7-9a29********
```

{% endcut %}