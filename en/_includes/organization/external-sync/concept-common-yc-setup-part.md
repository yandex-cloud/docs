For the synchronization agent to work correctly on the {{ yandex-cloud }} side, do the following:

* [Create](../../../iam/operations/sa/create.md) a service account for synchronization on the {{ org-full-name }} side.
* [Assign](../../../iam/operations/sa/assign-role-for-sa.md#binding-role-organization) the following [roles](../../../iam/concepts/access-control/roles.md) to the service account for the [organization](../../../organization/concepts/organization.md) the user pool is in:

    {% include [ad-sync-sa-roles](./ad-sync-sa-roles.md) %}

* Optionally, [create](../../../iam/operations/authentication/manage-authorized-keys.md#create-authorized-key) and save an [authorized key](../../../iam/concepts/authorization/key.md) for the service account.

    {% include [ad-sync-iam-via-metadata-warning](./ad-sync-iam-via-metadata-warning.md) %}