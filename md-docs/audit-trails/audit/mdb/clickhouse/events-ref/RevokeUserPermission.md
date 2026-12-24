[Документация Yandex Cloud](../../../../../index.md) > [Yandex Audit Trails](../../../../index.md) > Справочник аудитных логов (англ.) > mdb.clickhouse > RevokeUserPermission

# Managed Service for ClickHouse Audit Trails Events: RevokeUserPermission

## Event JSON schema {#yandex.cloud.audit.mdb.clickhouse.RevokeUserPermission2-schema}

```json
{
  "eventId": "string",
  "eventSource": "string",
  "eventType": "string",
  "eventTime": "string",
  "authentication": {
    "authenticated": "boolean",
    // Includes only one of the fields `subjectType`
    "subjectType": "string",
    // end of the list of possible fields
    // Includes only one of the fields `subjectId`
    "subjectId": "string",
    // end of the list of possible fields
    // Includes only one of the fields `subjectName`
    "subjectName": "string",
    // end of the list of possible fields
    // Includes only one of the fields `federationId`
    "federationId": "string",
    // end of the list of possible fields
    // Includes only one of the fields `federationName`
    "federationName": "string",
    // end of the list of possible fields
    // Includes only one of the fields `federationType`
    "federationType": "string",
    // end of the list of possible fields
    "tokenInfo": {
      "maskedIamToken": "string",
      // Includes only one of the fields `iamTokenId`
      "iamTokenId": "string",
      // end of the list of possible fields
      // Includes only one of the fields `impersonatorId`
      "impersonatorId": "string",
      // end of the list of possible fields
      // Includes only one of the fields `impersonatorType`
      "impersonatorType": "string",
      // end of the list of possible fields
      // Includes only one of the fields `impersonatorName`
      "impersonatorName": "string",
      // end of the list of possible fields
      // Includes only one of the fields `impersonatorFederationId`
      "impersonatorFederationId": "string",
      // end of the list of possible fields
      // Includes only one of the fields `impersonatorFederationName`
      "impersonatorFederationName": "string",
      // end of the list of possible fields
      // Includes only one of the fields `impersonatorFederationType`
      "impersonatorFederationType": "string"
      // end of the list of possible fields
    }
  },
  "authorization": {
    "authorized": "boolean"
  },
  "resourceMetadata": {
    "path": [
      {
        "resourceType": "string",
        "resourceId": "string",
        // Includes only one of the fields `resourceName`
        "resourceName": "string"
        // end of the list of possible fields
      }
    ]
  },
  "requestMetadata": {
    "remoteAddress": "string",
    "userAgent": "string",
    "requestId": "string",
    // Includes only one of the fields `remotePort`
    "remotePort": "string"
    // end of the list of possible fields
  },
  "eventStatus": "string",
  "error": {
    "code": "integer",
    "message": "string",
    "details": [
      "object"
    ]
  },
  "details": {
    "clusterId": "string",
    "userName": "string",
    "user": {
      "name": "string",
      "clusterId": "string",
      "permissions": [
        {
          "databaseName": "string"
        }
      ],
      "settings": {
        "readonly": "string",
        "allowDdl": "boolean",
        "allowIntrospectionFunctions": "boolean",
        "allowReorderPrewhereConditions": "boolean",
        "asyncSocketForRemote": "boolean",
        "asyncQuerySendingForRemote": "boolean",
        "connectTimeout": "string",
        "connectTimeoutWithFailover": "string",
        "connectTimeoutWithFailoverSecure": "string",
        "connectionsWithFailoverMaxTries": "string",
        "receiveTimeout": "string",
        "sendTimeout": "string",
        "idleConnectionTimeout": "string",
        "timeoutBeforeCheckingExecutionSpeed": "string",
        "insertQuorum": "string",
        "insertQuorumTimeout": "string",
        "insertQuorumParallel": "boolean",
        "selectSequentialConsistency": "boolean",
        "replicationAlterPartitionsSync": "string",
        "lightweightDeletesSync": "string",
        "maxReplicaDelayForDistributedQueries": "string",
        "fallbackToStaleReplicasForDistributedQueries": "boolean",
        "distributedProductMode": "string",
        "distributedAggregationMemoryEfficient": "boolean",
        "distributedDdlTaskTimeout": "string",
        "distributedDdlOutputMode": "string",
        "skipUnavailableShards": "boolean",
        "useHedgedRequests": "boolean",
        "hedgedConnectionTimeoutMs": "string",
        "loadBalancing": "string",
        "preferLocalhostReplica": "boolean",
        "compileExpressions": "boolean",
        "minCountToCompileExpression": "string",
        "maxBlockSize": "string",
        "minInsertBlockSizeRows": "string",
        "minInsertBlockSizeBytes": "string",
        "maxInsertBlockSize": "string",
        "maxPartitionsPerInsertBlock": "string",
        "minBytesToUseDirectIo": "string",
        "useUncompressedCache": "boolean",
        "mergeTreeMaxRowsToUseCache": "string",
        "mergeTreeMaxBytesToUseCache": "string",
        "mergeTreeMinRowsForConcurrentRead": "string",
        "mergeTreeMinBytesForConcurrentRead": "string",
        "maxBytesBeforeExternalGroupBy": "string",
        "maxBytesRatioBeforeExternalGroupBy": "number",
        "maxBytesRatioBeforeExternalSort": "number",
        "maxBytesBeforeExternalSort": "string",
        "groupByTwoLevelThreshold": "string",
        "groupByTwoLevelThresholdBytes": "string",
        "deduplicateBlocksInDependentMaterializedViews": "boolean",
        "localFilesystemReadMethod": "string",
        "remoteFilesystemReadMethod": "string",
        "priority": "string",
        "maxThreads": "string",
        "maxInsertThreads": "string",
        "maxMemoryUsage": "string",
        "maxMemoryUsageForUser": "string",
        "memoryOvercommitRatioDenominator": "string",
        "memoryOvercommitRatioDenominatorForUser": "string",
        "memoryUsageOvercommitMaxWaitMicroseconds": "string",
        "maxNetworkBandwidth": "string",
        "maxNetworkBandwidthForUser": "string",
        "maxNetworkBytes": "string",
        "maxRemoteReadNetworkBandwidth": "string",
        "maxRemoteWriteNetworkBandwidth": "string",
        "maxTemporaryDataOnDiskSizeForQuery": "string",
        "maxTemporaryDataOnDiskSizeForUser": "string",
        "maxConcurrentQueriesForUser": "string",
        "forceIndexByDate": "boolean",
        "forcePrimaryKey": "boolean",
        "maxRowsToRead": "string",
        "maxBytesToRead": "string",
        "readOverflowMode": "string",
        "maxRowsToGroupBy": "string",
        "groupByOverflowMode": "string",
        "maxRowsToSort": "string",
        "maxBytesToSort": "string",
        "sortOverflowMode": "string",
        "maxResultRows": "string",
        "maxResultBytes": "string",
        "resultOverflowMode": "string",
        "maxRowsInDistinct": "string",
        "maxBytesInDistinct": "string",
        "distinctOverflowMode": "string",
        "maxRowsToTransfer": "string",
        "maxBytesToTransfer": "string",
        "transferOverflowMode": "string",
        "maxExecutionTime": "string",
        "timeoutOverflowMode": "string",
        "maxRowsInSet": "string",
        "maxBytesInSet": "string",
        "setOverflowMode": "string",
        "maxRowsInJoin": "string",
        "maxBytesInJoin": "string",
        "joinOverflowMode": "string",
        "maxColumnsToRead": "string",
        "maxTemporaryColumns": "string",
        "maxTemporaryNonConstColumns": "string",
        "maxQuerySize": "string",
        "maxAstDepth": "string",
        "maxAstElements": "string",
        "maxExpandedAstElements": "string",
        "maxParserDepth": "string",
        "minExecutionSpeed": "string",
        "minExecutionSpeedBytes": "string",
        "useStatistics": "boolean",
        "useStatisticsForPartPruning": "boolean",
        "refreshStatisticsInterval": "string",
        "inputFormatValuesInterpretExpressions": "boolean",
        "inputFormatDefaultsForOmittedFields": "boolean",
        "inputFormatNullAsDefault": "boolean",
        "inputFormatWithNamesUseHeader": "boolean",
        "outputFormatJsonQuote_64bitIntegers": "boolean",
        "outputFormatJsonQuoteDenormals": "boolean",
        "dateTimeInputFormat": "string",
        "dateTimeOutputFormat": "string",
        "lowCardinalityAllowInNativeFormat": "boolean",
        "emptyResultForAggregationByEmptySet": "boolean",
        "formatRegexp": "string",
        "formatRegexpEscapingRule": "string",
        "formatRegexpSkipUnmatched": "boolean",
        "inputFormatParallelParsing": "boolean",
        "inputFormatImportNestedJson": "boolean",
        "formatAvroSchemaRegistryUrl": "string",
        "dataTypeDefaultNullable": "boolean",
        "httpConnectionTimeout": "string",
        "httpReceiveTimeout": "string",
        "httpSendTimeout": "string",
        "enableHttpCompression": "boolean",
        "sendProgressInHttpHeaders": "boolean",
        "httpHeadersProgressInterval": "string",
        "addHttpCorsHeader": "boolean",
        "cancelHttpReadonlyQueriesOnClientClose": "boolean",
        "maxHttpGetRedirects": "string",
        "httpMaxFieldNameSize": "string",
        "httpMaxFieldValueSize": "string",
        "quotaMode": "string",
        "asyncInsert": "boolean",
        "waitForAsyncInsert": "boolean",
        "waitForAsyncInsertTimeout": "string",
        "asyncInsertMaxDataSize": "string",
        "asyncInsertBusyTimeout": "string",
        "asyncInsertUseAdaptiveBusyTimeout": "boolean",
        "logQueryThreads": "boolean",
        "logQueryViews": "boolean",
        "logQueriesProbability": "number",
        "logProcessorsProfiles": "boolean",
        "useQueryCache": "boolean",
        "enableReadsFromQueryCache": "boolean",
        "enableWritesToQueryCache": "boolean",
        "queryCacheMinQueryRuns": "string",
        "queryCacheMinQueryDuration": "string",
        "queryCacheTtl": "string",
        "queryCacheMaxEntries": "string",
        "queryCacheMaxSizeInBytes": "string",
        "queryCacheTag": "string",
        "queryCacheShareBetweenUsers": "boolean",
        "queryCacheNondeterministicFunctionHandling": "string",
        "queryCacheSystemTableHandling": "string",
        "countDistinctImplementation": "string",
        "joinedSubqueryRequiresAlias": "boolean",
        "joinUseNulls": "boolean",
        "transformNullIn": "boolean",
        "insertNullAsDefault": "boolean",
        "joinAlgorithm": [
          "string"
        ],
        "anyJoinDistinctRightTableKeys": "boolean",
        "allowSuspiciousLowCardinalityTypes": "boolean",
        "flattenNested": "boolean",
        "memoryProfilerStep": "string",
        "memoryProfilerSampleProbability": "number",
        "maxFinalThreads": "string",
        "maxReadBufferSize": "string",
        "insertKeeperMaxRetries": "string",
        "databaseAtomicWaitForDropAndDetachSynchronously": "boolean",
        "doNotMergeAcrossPartitionsSelectFinal": "boolean",
        "ignoreMaterializedViewsWithDroppedTargetTable": "boolean",
        "enableAnalyzer": "boolean",
        "s3UseAdaptiveTimeouts": "boolean",
        "final": "boolean",
        "useHivePartitioning": "boolean",
        "showDataLakeCatalogsInSystemTables": "boolean",
        "compatibility": "string",
        "materializeTtlAfterModify": "boolean",
        "compile": "boolean",
        "minCountToCompile": "string",
        "asyncInsertThreads": "string",
        "asyncInsertStaleTimeout": "string"
      },
      "quotas": [
        {
          "intervalDuration": "string",
          "queries": "string",
          "errors": "string",
          "resultRows": "string",
          "readRows": "string",
          "executionTime": "string"
        }
      ],
      "connectionManager": {
        "connectionId": "string"
      },
      "authMethod": "string",
      "userConnectionManager": {
        "connectionId": "string",
        "connectionFolderId": "string",
        "secretFolderId": "string"
      },
      "deletionProtectionMode": "string",
      "constraints": "object"
    },
    "clusterName": "string"
  },
  "requestParameters": "object",
  "response": "object"
}
```

## Field description {#yandex.cloud.audit.mdb.clickhouse.RevokeUserPermission2}

#|
||Field | Description ||
|| eventId | **string** ||
|| eventSource | **string** ||
|| eventType | **string** ||
|| eventTime | **string** (date-time)

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| authentication | **[IamAuthentication](#yandex.cloud.audit.IamAuthentication)** ||
|| authorization | **[Authorization](#yandex.cloud.audit.Authorization)** ||
|| resourceMetadata | **[ResourceMetadata](#yandex.cloud.audit.ResourceMetadata)** ||
|| requestMetadata | **[RequestMetadata](#yandex.cloud.audit.RequestMetadata)** ||
|| eventStatus | **enum** (EventStatus)

- `STARTED`
- `ERROR`
- `DONE`
- `CANCELLED`
- `RUNNING` ||
|| error | **[Status](#google.rpc.Status)**

The error result of the operation in case of failure or cancellation. ||
|| details | **[UserEventDetails](#yandex.cloud.audit.mdb.clickhouse.UserEventDetails)** ||
|| requestParameters | **object** ||
|| response | **object** ||
|#

## IamAuthentication {#yandex.cloud.audit.IamAuthentication}

#|
||Field | Description ||
|| authenticated | **boolean** ||
|| subjectType | **enum** (IamSubjectType)

Includes only one of the fields `subjectType`.

- `YANDEX_PASSPORT_USER_ACCOUNT`
- `SERVICE_ACCOUNT`
- `FEDERATED_USER_ACCOUNT`
- `SSH_USER`
- `KUBERNETES_USER` ||
|| subjectId | **string**

Includes only one of the fields `subjectId`. ||
|| subjectName | **string**

Includes only one of the fields `subjectName`. ||
|| federationId | **string**

Includes only one of the fields `federationId`. ||
|| federationName | **string**

Includes only one of the fields `federationName`. ||
|| federationType | **enum** (FederationType)

Includes only one of the fields `federationType`.

- `GLOBAL_FEDERATION`
- `PRIVATE_FEDERATION` ||
|| tokenInfo | **[IamTokenInfo](#yandex.cloud.audit.IamAuthentication.IamTokenInfo)** ||
|#

## IamTokenInfo {#yandex.cloud.audit.IamAuthentication.IamTokenInfo}

#|
||Field | Description ||
|| maskedIamToken | **string** ||
|| iamTokenId | **string**

Includes only one of the fields `iamTokenId`. ||
|| impersonatorId | **string**

Includes only one of the fields `impersonatorId`. ||
|| impersonatorType | **enum** (IamSubjectType)

Includes only one of the fields `impersonatorType`.

- `YANDEX_PASSPORT_USER_ACCOUNT`
- `SERVICE_ACCOUNT`
- `FEDERATED_USER_ACCOUNT`
- `SSH_USER`
- `KUBERNETES_USER` ||
|| impersonatorName | **string**

Includes only one of the fields `impersonatorName`. ||
|| impersonatorFederationId | **string**

Includes only one of the fields `impersonatorFederationId`. ||
|| impersonatorFederationName | **string**

Includes only one of the fields `impersonatorFederationName`. ||
|| impersonatorFederationType | **enum** (FederationType)

Includes only one of the fields `impersonatorFederationType`.

- `GLOBAL_FEDERATION`
- `PRIVATE_FEDERATION` ||
|#

## Authorization {#yandex.cloud.audit.Authorization}

#|
||Field | Description ||
|| authorized | **boolean** ||
|#

## ResourceMetadata {#yandex.cloud.audit.ResourceMetadata}

#|
||Field | Description ||
|| path[] | **[Resource](#yandex.cloud.audit.Resource)** ||
|#

## Resource {#yandex.cloud.audit.Resource}

#|
||Field | Description ||
|| resourceType | **string** ||
|| resourceId | **string** ||
|| resourceName | **string**

Includes only one of the fields `resourceName`. ||
|#

## RequestMetadata {#yandex.cloud.audit.RequestMetadata}

#|
||Field | Description ||
|| remoteAddress | **string** ||
|| userAgent | **string** ||
|| requestId | **string** ||
|| remotePort | **string** (int64)

Includes only one of the fields `remotePort`. ||
|#

## Status {#google.rpc.Status}

The error result of the operation in case of failure or cancellation.

#|
||Field | Description ||
|| code | **integer** (int32)

Error code. An enum value of [google.rpc.Code](https://github.com/googleapis/googleapis/blob/master/google/rpc/code.proto). ||
|| message | **string**

An error message. ||
|| details[] | **object**

A list of messages that carry the error details. ||
|#

## UserEventDetails {#yandex.cloud.audit.mdb.clickhouse.UserEventDetails}

#|
||Field | Description ||
|| clusterId | **string** ||
|| userName | **string** ||
|| user | **[User](#yandex.cloud.mdb.clickhouse.v1.User)** ||
|| clusterName | **string** ||
|#

## User {#yandex.cloud.mdb.clickhouse.v1.User}

#|
||Field | Description ||
|| name | **string** ||
|| clusterId | **string** ||
|| permissions[] | **[Permission](#yandex.cloud.mdb.clickhouse.v1.Permission)** ||
|| settings | **[UserSettings](#yandex.cloud.mdb.clickhouse.v1.UserSettings)** ||
|| quotas[] | **[UserQuota](#yandex.cloud.mdb.clickhouse.v1.UserQuota)** ||
|| connectionManager | **[ConnectionManager](#yandex.cloud.mdb.clickhouse.v1.ConnectionManager)** ||
|| authMethod | **enum** (AuthMethod)

- `AUTH_METHOD_PASSWORD`
- `AUTH_METHOD_IAM` ||
|| userConnectionManager | **[UserConnectionManager](#yandex.cloud.mdb.v1.UserConnectionManager)** ||
|| deletionProtectionMode | **enum** (DeletionProtectionMode)

- `DELETION_PROTECTION_MODE_DISABLED`
- `DELETION_PROTECTION_MODE_ENABLED`
- `DELETION_PROTECTION_MODE_INHERITED` ||
|| constraints | **object** (map<**string**, **[SettingConstraint](#yandex.cloud.mdb.clickhouse.v1.SettingConstraint)**>) ||
|#

## Permission {#yandex.cloud.mdb.clickhouse.v1.Permission}

#|
||Field | Description ||
|| databaseName | **string** ||
|#

## UserSettings {#yandex.cloud.mdb.clickhouse.v1.UserSettings}

#|
||Field | Description ||
|| readonly | **string** (int64) ||
|| allowDdl | **boolean** ||
|| allowIntrospectionFunctions | **boolean** ||
|| allowReorderPrewhereConditions | **boolean** ||
|| asyncSocketForRemote | **boolean** ||
|| asyncQuerySendingForRemote | **boolean** ||
|| connectTimeout | **string** (int64) ||
|| connectTimeoutWithFailover | **string** (int64) ||
|| connectTimeoutWithFailoverSecure | **string** (int64) ||
|| connectionsWithFailoverMaxTries | **string** (int64) ||
|| receiveTimeout | **string** (int64) ||
|| sendTimeout | **string** (int64) ||
|| idleConnectionTimeout | **string** (int64) ||
|| timeoutBeforeCheckingExecutionSpeed | **string** (int64) ||
|| insertQuorum | **string** (int64) ||
|| insertQuorumTimeout | **string** (int64) ||
|| insertQuorumParallel | **boolean** ||
|| selectSequentialConsistency | **boolean** ||
|| replicationAlterPartitionsSync | **string** (int64) ||
|| lightweightDeletesSync | **string** (int64) ||
|| maxReplicaDelayForDistributedQueries | **string** (int64) ||
|| fallbackToStaleReplicasForDistributedQueries | **boolean** ||
|| distributedProductMode | **enum** (DistributedProductMode)

- `DISTRIBUTED_PRODUCT_MODE_DENY`
- `DISTRIBUTED_PRODUCT_MODE_LOCAL`
- `DISTRIBUTED_PRODUCT_MODE_GLOBAL`
- `DISTRIBUTED_PRODUCT_MODE_ALLOW` ||
|| distributedAggregationMemoryEfficient | **boolean** ||
|| distributedDdlTaskTimeout | **string** (int64) ||
|| distributedDdlOutputMode | **enum** (DistributedDdlOutputMode)

- `DISTRIBUTED_DDL_OUTPUT_MODE_THROW`
- `DISTRIBUTED_DDL_OUTPUT_MODE_NONE`
- `DISTRIBUTED_DDL_OUTPUT_MODE_NULL_STATUS_ON_TIMEOUT`
- `DISTRIBUTED_DDL_OUTPUT_MODE_NEVER_THROW`
- `DISTRIBUTED_DDL_OUTPUT_MODE_NONE_ONLY_ACTIVE`
- `DISTRIBUTED_DDL_OUTPUT_MODE_NULL_STATUS_ON_TIMEOUT_ONLY_ACTIVE`
- `DISTRIBUTED_DDL_OUTPUT_MODE_THROW_ONLY_ACTIVE` ||
|| skipUnavailableShards | **boolean** ||
|| useHedgedRequests | **boolean** ||
|| hedgedConnectionTimeoutMs | **string** (int64) ||
|| loadBalancing | **enum** (LoadBalancing)

- `LOAD_BALANCING_RANDOM`
- `LOAD_BALANCING_NEAREST_HOSTNAME`
- `LOAD_BALANCING_IN_ORDER`
- `LOAD_BALANCING_FIRST_OR_RANDOM`
- `LOAD_BALANCING_ROUND_ROBIN`
- `LOAD_BALANCING_HOSTNAME_LONGEST_COMMON_PREFIX`
- `LOAD_BALANCING_HOSTNAME_LONGEST_COMMON_SUFFIX` ||
|| preferLocalhostReplica | **boolean** ||
|| compileExpressions | **boolean** ||
|| minCountToCompileExpression | **string** (int64) ||
|| maxBlockSize | **string** (int64) ||
|| minInsertBlockSizeRows | **string** (int64) ||
|| minInsertBlockSizeBytes | **string** (int64) ||
|| maxInsertBlockSize | **string** (int64) ||
|| maxPartitionsPerInsertBlock | **string** (int64) ||
|| minBytesToUseDirectIo | **string** (int64) ||
|| useUncompressedCache | **boolean** ||
|| mergeTreeMaxRowsToUseCache | **string** (int64) ||
|| mergeTreeMaxBytesToUseCache | **string** (int64) ||
|| mergeTreeMinRowsForConcurrentRead | **string** (int64) ||
|| mergeTreeMinBytesForConcurrentRead | **string** (int64) ||
|| maxBytesBeforeExternalGroupBy | **string** (int64) ||
|| maxBytesRatioBeforeExternalGroupBy | **number** (double) ||
|| maxBytesRatioBeforeExternalSort | **number** (double) ||
|| maxBytesBeforeExternalSort | **string** (int64) ||
|| groupByTwoLevelThreshold | **string** (int64) ||
|| groupByTwoLevelThresholdBytes | **string** (int64) ||
|| deduplicateBlocksInDependentMaterializedViews | **boolean** ||
|| localFilesystemReadMethod | **enum** (LocalFilesystemReadMethod)

- `LOCAL_FILESYSTEM_READ_METHOD_READ`
- `LOCAL_FILESYSTEM_READ_METHOD_PREAD_THREADPOOL`
- `LOCAL_FILESYSTEM_READ_METHOD_PREAD`
- `LOCAL_FILESYSTEM_READ_METHOD_NMAP`
- `LOCAL_FILESYSTEM_READ_METHOD_IO_URING` ||
|| remoteFilesystemReadMethod | **enum** (RemoteFilesystemReadMethod)

- `REMOTE_FILESYSTEM_READ_METHOD_READ`
- `REMOTE_FILESYSTEM_READ_METHOD_THREADPOOL` ||
|| priority | **string** (int64) ||
|| maxThreads | **string** (int64) ||
|| maxInsertThreads | **string** (int64) ||
|| maxMemoryUsage | **string** (int64) ||
|| maxMemoryUsageForUser | **string** (int64) ||
|| memoryOvercommitRatioDenominator | **string** (int64) ||
|| memoryOvercommitRatioDenominatorForUser | **string** (int64) ||
|| memoryUsageOvercommitMaxWaitMicroseconds | **string** (int64) ||
|| maxNetworkBandwidth | **string** (int64) ||
|| maxNetworkBandwidthForUser | **string** (int64) ||
|| maxNetworkBytes | **string** (int64) ||
|| maxRemoteReadNetworkBandwidth | **string** (int64) ||
|| maxRemoteWriteNetworkBandwidth | **string** (int64) ||
|| maxTemporaryDataOnDiskSizeForQuery | **string** (int64) ||
|| maxTemporaryDataOnDiskSizeForUser | **string** (int64) ||
|| maxConcurrentQueriesForUser | **string** (int64) ||
|| forceIndexByDate | **boolean** ||
|| forcePrimaryKey | **boolean** ||
|| maxRowsToRead | **string** (int64) ||
|| maxBytesToRead | **string** (int64) ||
|| readOverflowMode | **enum** (OverflowMode)

- `OVERFLOW_MODE_THROW`
- `OVERFLOW_MODE_BREAK` ||
|| maxRowsToGroupBy | **string** (int64) ||
|| groupByOverflowMode | **enum** (GroupByOverflowMode)

- `GROUP_BY_OVERFLOW_MODE_THROW`
- `GROUP_BY_OVERFLOW_MODE_BREAK`
- `GROUP_BY_OVERFLOW_MODE_ANY` ||
|| maxRowsToSort | **string** (int64) ||
|| maxBytesToSort | **string** (int64) ||
|| sortOverflowMode | **enum** (OverflowMode)

- `OVERFLOW_MODE_THROW`
- `OVERFLOW_MODE_BREAK` ||
|| maxResultRows | **string** (int64) ||
|| maxResultBytes | **string** (int64) ||
|| resultOverflowMode | **enum** (OverflowMode)

- `OVERFLOW_MODE_THROW`
- `OVERFLOW_MODE_BREAK` ||
|| maxRowsInDistinct | **string** (int64) ||
|| maxBytesInDistinct | **string** (int64) ||
|| distinctOverflowMode | **enum** (OverflowMode)

- `OVERFLOW_MODE_THROW`
- `OVERFLOW_MODE_BREAK` ||
|| maxRowsToTransfer | **string** (int64) ||
|| maxBytesToTransfer | **string** (int64) ||
|| transferOverflowMode | **enum** (OverflowMode)

- `OVERFLOW_MODE_THROW`
- `OVERFLOW_MODE_BREAK` ||
|| maxExecutionTime | **string** (int64) ||
|| timeoutOverflowMode | **enum** (OverflowMode)

- `OVERFLOW_MODE_THROW`
- `OVERFLOW_MODE_BREAK` ||
|| maxRowsInSet | **string** (int64) ||
|| maxBytesInSet | **string** (int64) ||
|| setOverflowMode | **enum** (OverflowMode)

- `OVERFLOW_MODE_THROW`
- `OVERFLOW_MODE_BREAK` ||
|| maxRowsInJoin | **string** (int64) ||
|| maxBytesInJoin | **string** (int64) ||
|| joinOverflowMode | **enum** (OverflowMode)

- `OVERFLOW_MODE_THROW`
- `OVERFLOW_MODE_BREAK` ||
|| maxColumnsToRead | **string** (int64) ||
|| maxTemporaryColumns | **string** (int64) ||
|| maxTemporaryNonConstColumns | **string** (int64) ||
|| maxQuerySize | **string** (int64) ||
|| maxAstDepth | **string** (int64) ||
|| maxAstElements | **string** (int64) ||
|| maxExpandedAstElements | **string** (int64) ||
|| maxParserDepth | **string** (int64) ||
|| minExecutionSpeed | **string** (int64) ||
|| minExecutionSpeedBytes | **string** (int64) ||
|| useStatistics | **boolean** ||
|| useStatisticsForPartPruning | **boolean** ||
|| refreshStatisticsInterval | **string** (int64) ||
|| inputFormatValuesInterpretExpressions | **boolean** ||
|| inputFormatDefaultsForOmittedFields | **boolean** ||
|| inputFormatNullAsDefault | **boolean** ||
|| inputFormatWithNamesUseHeader | **boolean** ||
|| outputFormatJsonQuote_64bitIntegers | **boolean** ||
|| outputFormatJsonQuoteDenormals | **boolean** ||
|| dateTimeInputFormat | **enum** (DateTimeInputFormat)

- `DATE_TIME_INPUT_FORMAT_BEST_EFFORT`
- `DATE_TIME_INPUT_FORMAT_BASIC`
- `DATE_TIME_INPUT_FORMAT_BEST_EFFORT_US` ||
|| dateTimeOutputFormat | **enum** (DateTimeOutputFormat)

- `DATE_TIME_OUTPUT_FORMAT_SIMPLE`
- `DATE_TIME_OUTPUT_FORMAT_ISO`
- `DATE_TIME_OUTPUT_FORMAT_UNIX_TIMESTAMP` ||
|| lowCardinalityAllowInNativeFormat | **boolean** ||
|| emptyResultForAggregationByEmptySet | **boolean** ||
|| formatRegexp | **string** ||
|| formatRegexpEscapingRule | **enum** (FormatRegexpEscapingRule)

- `FORMAT_REGEXP_ESCAPING_RULE_ESCAPED`
- `FORMAT_REGEXP_ESCAPING_RULE_QUOTED`
- `FORMAT_REGEXP_ESCAPING_RULE_CSV`
- `FORMAT_REGEXP_ESCAPING_RULE_JSON`
- `FORMAT_REGEXP_ESCAPING_RULE_XML`
- `FORMAT_REGEXP_ESCAPING_RULE_RAW` ||
|| formatRegexpSkipUnmatched | **boolean** ||
|| inputFormatParallelParsing | **boolean** ||
|| inputFormatImportNestedJson | **boolean** ||
|| formatAvroSchemaRegistryUrl | **string** ||
|| dataTypeDefaultNullable | **boolean** ||
|| httpConnectionTimeout | **string** (int64) ||
|| httpReceiveTimeout | **string** (int64) ||
|| httpSendTimeout | **string** (int64) ||
|| enableHttpCompression | **boolean** ||
|| sendProgressInHttpHeaders | **boolean** ||
|| httpHeadersProgressInterval | **string** (int64) ||
|| addHttpCorsHeader | **boolean** ||
|| cancelHttpReadonlyQueriesOnClientClose | **boolean** ||
|| maxHttpGetRedirects | **string** (int64) ||
|| httpMaxFieldNameSize | **string** (int64) ||
|| httpMaxFieldValueSize | **string** (int64) ||
|| quotaMode | **enum** (QuotaMode)

- `QUOTA_MODE_DEFAULT`
- `QUOTA_MODE_KEYED`
- `QUOTA_MODE_KEYED_BY_IP` ||
|| asyncInsert | **boolean** ||
|| waitForAsyncInsert | **boolean** ||
|| waitForAsyncInsertTimeout | **string** (int64) ||
|| asyncInsertMaxDataSize | **string** (int64) ||
|| asyncInsertBusyTimeout | **string** (int64) ||
|| asyncInsertUseAdaptiveBusyTimeout | **boolean** ||
|| logQueryThreads | **boolean** ||
|| logQueryViews | **boolean** ||
|| logQueriesProbability | **number** (double) ||
|| logProcessorsProfiles | **boolean** ||
|| useQueryCache | **boolean** ||
|| enableReadsFromQueryCache | **boolean** ||
|| enableWritesToQueryCache | **boolean** ||
|| queryCacheMinQueryRuns | **string** (int64) ||
|| queryCacheMinQueryDuration | **string** (int64) ||
|| queryCacheTtl | **string** (int64) ||
|| queryCacheMaxEntries | **string** (int64) ||
|| queryCacheMaxSizeInBytes | **string** (int64) ||
|| queryCacheTag | **string** ||
|| queryCacheShareBetweenUsers | **boolean** ||
|| queryCacheNondeterministicFunctionHandling | **enum** (QueryCacheNondeterministicFunctionHandling)

- `QUERY_CACHE_NONDETERMINISTIC_FUNCTION_HANDLING_THROW`
- `QUERY_CACHE_NONDETERMINISTIC_FUNCTION_HANDLING_SAVE`
- `QUERY_CACHE_NONDETERMINISTIC_FUNCTION_HANDLING_IGNORE` ||
|| queryCacheSystemTableHandling | **enum** (QueryCacheSystemTableHandling)

- `QUERY_CACHE_SYSTEM_TABLE_HANDLING_THROW`
- `QUERY_CACHE_SYSTEM_TABLE_HANDLING_SAVE`
- `QUERY_CACHE_SYSTEM_TABLE_HANDLING_IGNORE` ||
|| countDistinctImplementation | **enum** (CountDistinctImplementation)

- `COUNT_DISTINCT_IMPLEMENTATION_UNIQ`
- `COUNT_DISTINCT_IMPLEMENTATION_UNIQ_COMBINED`
- `COUNT_DISTINCT_IMPLEMENTATION_UNIQ_COMBINED_64`
- `COUNT_DISTINCT_IMPLEMENTATION_UNIQ_HLL_12`
- `COUNT_DISTINCT_IMPLEMENTATION_UNIQ_EXACT` ||
|| joinedSubqueryRequiresAlias | **boolean** ||
|| joinUseNulls | **boolean** ||
|| transformNullIn | **boolean** ||
|| insertNullAsDefault | **boolean** ||
|| joinAlgorithm[] | **enum** (JoinAlgorithm)

- `JOIN_ALGORITHM_HASH`
- `JOIN_ALGORITHM_PARALLEL_HASH`
- `JOIN_ALGORITHM_PARTIAL_MERGE`
- `JOIN_ALGORITHM_DIRECT`
- `JOIN_ALGORITHM_AUTO`
- `JOIN_ALGORITHM_FULL_SORTING_MERGE`
- `JOIN_ALGORITHM_PREFER_PARTIAL_MERGE` ||
|| anyJoinDistinctRightTableKeys | **boolean** ||
|| allowSuspiciousLowCardinalityTypes | **boolean** ||
|| flattenNested | **boolean** ||
|| memoryProfilerStep | **string** (int64) ||
|| memoryProfilerSampleProbability | **number** (double) ||
|| maxFinalThreads | **string** (int64) ||
|| maxReadBufferSize | **string** (int64) ||
|| insertKeeperMaxRetries | **string** (int64) ||
|| databaseAtomicWaitForDropAndDetachSynchronously | **boolean** ||
|| doNotMergeAcrossPartitionsSelectFinal | **boolean** ||
|| ignoreMaterializedViewsWithDroppedTargetTable | **boolean** ||
|| enableAnalyzer | **boolean** ||
|| s3UseAdaptiveTimeouts | **boolean** ||
|| final | **boolean** ||
|| useHivePartitioning | **boolean** ||
|| showDataLakeCatalogsInSystemTables | **boolean** ||
|| compatibility | **string** ||
|| materializeTtlAfterModify | **boolean** ||
|| compile | **boolean** ||
|| minCountToCompile | **string** (int64) ||
|| asyncInsertThreads | **string** (int64) ||
|| asyncInsertStaleTimeout | **string** (int64) ||
|#

## UserQuota {#yandex.cloud.mdb.clickhouse.v1.UserQuota}

#|
||Field | Description ||
|| intervalDuration | **string** (int64) ||
|| queries | **string** (int64) ||
|| errors | **string** (int64) ||
|| resultRows | **string** (int64) ||
|| readRows | **string** (int64) ||
|| executionTime | **string** (int64) ||
|#

## ConnectionManager {#yandex.cloud.mdb.clickhouse.v1.ConnectionManager}

#|
||Field | Description ||
|| connectionId | **string** ||
|#

## UserConnectionManager {#yandex.cloud.mdb.v1.UserConnectionManager}

#|
||Field | Description ||
|| connectionId | **string** ||
|| connectionFolderId | **string** ||
|| secretFolderId | **string** ||
|#

## SettingConstraint {#yandex.cloud.mdb.clickhouse.v1.SettingConstraint}

#|
||Field | Description ||
|| min | **string** ||
|| max | **string** ||
|| readonly | **boolean** ||
|#