Call the [ManagedRepackService.LaunchRepack](../../../managed-postgresql/api-ref/grpc/ManagedRepack/launchRepack.md) method, e.g., via the following {{ api-examples.grpc.tool }} request:

```bash
grpcurl \
  -format json \
  -import-path ~/cloudapi/ \
  -import-path ~/cloudapi/third_party/googleapis/ \
  -proto ~/cloudapi/yandex/cloud/mdb/postgresql/v1/managed_repack_service.proto \
  -rpc-header "Authorization: Bearer $IAM_TOKEN" \
  -d '{
        "cluster_id": "<cluster_ID>",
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
      }' \
  {{ api-host-mdb }}:{{ port-https }} \
  yandex.cloud.mdb.postgresql.v1.ManagedRepackService.LaunchRepack
```

Where:

* `cluster_id`: {{ mpg-full-name }} cluster ID.

    You can get the cluster ID in the with the [list of clusters in the folder](../../../managed-postgresql/operations/cluster-list.md#list-clusters).
* `type`: Type of objects to repack. You can only provide objects of the same type in a single request. The possible values are as follows:

    * `REPACK_TYPE_TABLE`: Table.
    * `REPACK_TYPE_INDEX`: Index.
* `dbname`: Name of the database that has target objects.
* `targets`: List of target objects:
    * `schema`: Schema the target object refers to.
    * `name`: Object name.

        To specify all objects in the schema, put `"all_in_schema": true` instead of the name.

{% cut "Call example" %}

```bash
grpcurl \
  -format json \
  -import-path ~/cloudapi/ \
  -import-path ~/cloudapi/third_party/googleapis/ \
  -proto ~/cloudapi/yandex/cloud/mdb/postgresql/v1/managed_repack_service.proto \
  -rpc-header "Authorization: Bearer $IAM_TOKEN" \
  -d '{
        "cluster_id": "c9qbr99vea28********",
        "spec": {
          "type": "REPACK_TYPE_TABLE",
          "dbname": "db1",
          "targets": [
            {
              "schema": "public",
              "name": "customers"
            },
            {
              "schema": "public",
              "name": "employees"
            },
            {
              "schema": "public",
              "name": "products"
            }
          ]
        }
      }' \
  {{ api-host-mdb }}:{{ port-https }} \
  yandex.cloud.mdb.postgresql.v1.ManagedRepackService.LaunchRepack \
  | jq
```

Result:

```json
{
  "running": {
    "clusterId": "c9qbr99vea28********",
    "startTime": "2026-10-22T05:08:24Z",
    "spec": {
      "type": "REPACK_TYPE_TABLE",
      "dbname": "db1",
      "targets": [
        {
          "schema": "public",
          "name": "customers"
        },
        {
          "schema": "public",
          "name": "employees"
        },
        {
          "schema": "public",
          "name": "products"
        }
      ]
    },
    "launchId": "983d1818-63c5-4313-a427-18cb********"
  }
}
```

{% endcut %}