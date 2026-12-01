### sync_settings {#config-sync-settings}

Synchronization settings:

* `interval`: Synchronization interval. This is an optional setting. The default value is 240 seconds.
* `allow_to_capture_users`: Allows to update an existing user in the  {{ org-full-name }} pool if their login matches that of the external directory user that needs to be synchronized. The possible values are as follows:

    * `true`: Synchronization agent will update existing {{ org-full-name }} users to bring them in line with the external directory accounts.
    * `false`: Synchronization agent will not update existing {{ org-full-name }} users. If it detects matching user logins in the pool and the external directory, the synchronization process will throw an error.
* `allow_to_capture_groups`: Allows to update an existing {{ org-full-name }} user group if its name matches that of an external directory group that needs to be synchronized. The possible values are as follows:

    * `true`: Synchronization agent will update existing {{ org-full-name }} user groups to bring them in line with the external directory groups.
    * `false`: Synchronization agent will not update existing {{ org-full-name }} groups. If it detects matching group names in the pool and the external directory, the synchronization process will throw an error.
* `replacement_domain`: [Domain](../../../organization/concepts/domains.md) associated with the {{ org-full-name }} user pool to which synchronized users and groups belong. Here is an example: `newdomain.idp.{{ dns-ns-host-sld }}`.

    This is an optional setting. Specify the `replacement_domain` value only if the domain name associated with the user pool does not match the domain name used by the external directory.
* `user_attribute_mapping`: User attribute mapping settings:

    * `source`: User attribute name obtained from the external directory and different from the [default one](../../../organization/concepts/sync-external/ldap-sync.md#sync-objects).

        To disable attribute synchronization, leave empty: `source: ""`.
    * `target`: Name of the attribute in {{ yandex-cloud }} you want to configure mapping with (or disable synchronization for). For the list of available values, see **User attributes** in [{#T}](../../../organization/concepts/sync-external/ldap-sync.md#sync-objects).
    * `type`: Selecting an action to take with the specified attribute. The possible values are as follows:

        * `direct`: Configure attribute mapping.
        * `empty`: Disable attribute synchronization.
    This is an optional setting. You should specify the `user_attribute_mapping` value only if you need to map user attribute names different from the default ones for the external directory or to disable synchronization of individual attributes.
* `group_attribute_mapping`: User group attribute mapping settings:

    * `source`: User group attribute name obtained from the external directory and different from the [default one](../../../organization/concepts/sync-external/ldap-sync.md#sync-objects).

        To disable attribute synchronization, leave empty: `source: ""`.
    * `target`: Name of the attribute in {{ yandex-cloud }} you want to configure mapping with (or disable synchronization for). For the list of available values, see **User group attributes** in [{#T}](../../../organization/concepts/sync-external/ldap-sync.md#sync-objects).
    * `type`: Selecting an action to take with the specified attribute. The possible values are as follows:

        * `direct`: Configure attribute mapping.
        * `empty`: Disable attribute synchronization.
    This is an optional setting. You should specify the `group_attribute_mapping` value only if you need to map user group attribute names different from the default ones for the external directory or to disable synchronization of individual attributes.
* `filter`: Filtering settings of synchronized objects on the external directory side:

    * `domain`: Name of LDAP server domain the agent will synchronize users and groups in.
    * `groups`: List of external directory user groups the agent will synchronize users in. You can specify one or more groups; filtering by multiple groups will use the `OR` logic.

        {% note info %}

        The `groups` parameter only affects user synchronization and not user group synchronization settings.

        {% endnote %}

    If you do not set up the filtering of synchronized objects, the {{ ad-sync-agent }} agent will try to synchronize all [available objects](../../../organization/concepts/sync-external/ldap-sync.md#sync-objects) in the external directory.
* `remove_user_behavior`: Controls what action should be applied to users on the {{ yandex-cloud }} side if the corresponding ones on the external directory side were deleted or ceased to satisfy the conditions specified in `sync_settings.filter`. This is an optional setting. The possible values are as follows:

    * `remove`: Users who were deleted ceased to satisfy the filter criteria will be deleted on the {{ org-full-name }} side. This is the default action.
    * `block`: Users who were deleted ceased to satisfy the filter criteria will be deactivated on the {{ org-full-name }} side.

    {% note info %}

    If synchronization reveals that a user group was deleted or ceased to satisfy the filter criteria on the external directory side, such a group will be deleted on the {{ org-full-name }} side.

    {% endnote %}

* `ldap_settings`: Additional synchronization settings specific to the external LDAP directory type:

    * `external_id_attribute`: Attribute name on the external directory side containing the unique entry ID, e.g., `ipaUniqueID` for FreeIPA.
    * `dn_attribute`: Operational attribute name of the external directory containing the entry DN, e.g., `entryDN` for FreeIPA.
    * `user_object_class`: Object class used to store user data on the external directory side, e.g., `inetOrgPerson` for FreeIPA. For more on possible object classes and their attributes, see [{#T}](../../../organization/concepts/sync-external/ldap-sync.md#sync-objects).
    * `group_object_class`: Object class used to store user group data on the external directory side, e.g., `ipausergroup` for FreeIPA.
    * `account_disabled_attribute`: Attribute name on the external directory side containing the user state (active/inactive), e.g., `nsAccountLock` for FreeIPA.
    * `account_disabled_value`: Attribute value specified in the `account_disabled_attribute` field which means the account is inactive. Example: `TRUE`.
    * `account_enabled_value`: Attribute value specified in the `account_disabled_attribute` field which means the account is active. Example: `FALSE`.
    * `password_attribute`: Attribute name on the external directory side containing the user password (password hash), e.g., `userPassword` for FreeIPA.
    * `delta_sync_mode`: Synchronization mode. Only the full synchronization mode is currently supported (`full_sync`).
