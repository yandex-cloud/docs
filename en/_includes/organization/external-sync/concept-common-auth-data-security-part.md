With the permission check enabled, as soon as you start the synchronization agent, it checks that the following conditions are met:

{% list tabs group=operating_system %}

- Linux {#linux}

  * The files are owned by the user who started the agent.
  * Read and write permissions for the files are granted to their owner only (`chmod 600`).

- Windows {#windows}

  * Inheritance of access permissions is off for the files.
  * Only the `System` and `Local Administrator` subjects, and/or subjects of the `BUILTIN\Administrators` group, have full access (`FullAccess`) to the files.
  * Only the user who started the agent has read permission for the files.

{% endlist %}

If the agent detects a violation of these conditions at startup, execution terminates with an error.

You can turn the access permission check for sensitive data files on and off using the agent's `check_config_permissions` configuration setting.