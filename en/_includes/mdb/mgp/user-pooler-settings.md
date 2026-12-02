User-level Odyssey connection pooler settings apply only to that specific user. If an individual setting is omitted, the respective cluster-level setting is used instead.

User-level settings apply to connections only if there is a relevant [authentication rule](../../../managed-greenplum/concepts/user-authentication.md) whose `user` field matches the username.