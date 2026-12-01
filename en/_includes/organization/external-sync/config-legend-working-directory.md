### working_directory {#config-working-directory}

Path to the directory that stores the files the agent needs to operate. This is an optional setting.

If this parameter is not set, the system will use the directory containing the agent's executable as the working directory. By default, the agent's executable resides in the following directories:

* `/etc/yc-identityhub-sync-agent/` (for Linux)
* `C:\\ProgramData\\YcIdentityHubSyncAgent\\` (for Windows)