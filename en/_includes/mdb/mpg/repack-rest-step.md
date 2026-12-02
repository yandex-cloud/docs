Use the [ManagedRepack.LaunchRepack](../../../managed-postgresql/api-ref/ManagedRepack/launchRepack.md) method and run a request, e.g., through {{ api-examples.rest.tool }}:

```bash
curl \
  --request POST \
  --header "Authorization: Bearer $IAM_TOKEN" \
  --header "Content-Type: application/json" \
  --url 'https://{{ api-host-mdb }}/managed-postgresql/v1/clusters/<cluster_ID>:managedRepack_launch' \
  --data '{
            "spec": {
              "type": "<object_type>",
              "dbname": "<DB_name>",
              "targets": [
                {
                  "schema": "<schema>",
                  "name": "<object_name_1>"
                },
                {
                  "schema": "<schema>",
                  "name": "<object_name_2>"
                },
                ...
                {
                  "schema": "<schema>",
                  "name": "<object_name_n>"
                }
              ]
            }
          }'
```

Where:

* `<cluster_ID>`: {{ mpg-full-name }} cluster ID.

    You can get the cluster ID in the with the [list of clusters in the folder](../../../managed-postgresql/operations/cluster-list.md#list-clusters).
* `type`: Type of objects to repack. You can only provide objects of the same type in a single request. The possible values are as follows:

    * `REPACK_TYPE_TABLE`: Table.
    * `REPACK_TYPE_INDEX`: Index.
* `dbname`: Name of the database that has target objects.
* `targets`: List of target objects:
    * `schema`: Schema the target object refers to.
    * `name`: Object name.

        To specify all objects in the schema, put `"allInSchema": true` instead of the name.

{% cut "Query example" %}

```bash
curl \
  --request POST \
  --header "Authorization: Bearer $IAM_TOKEN" \
  --header "Content-Type: application/json" \
  --url 'https://{{ api-host-mdb }}/managed-postgresql/v1/clusters/c9qbr99vea28********:managedRepack_launch' \
  --data '{
            "spec": {
              "type": "REPACK_TYPE_TABLE",
              "dbname": "db1",
              "targets": [
                {
                  "schema": "public",
                  "allInSchema": true
                }
              ]
            }
          }' \
  | jq
```

Result:

```json
{
  "running": {
    "clusterId": "c9qbr99vea28********",
    "startTime": "2026-10-21T19:30:33Z",
    "spec": {
      "type": "REPACK_TYPE_TABLE",
      "dbname": "db1",
      "targets": [
        {
          "schema": "public",
          "allInSchema": true
        }
      ]
    },
    "launchId": "14f218d0-63e6-4eb8-9fbc-1fdd********"
  }
}
```

{% endcut %}