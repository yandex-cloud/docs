{{ ad-sync-agent }} logs the events taking place during synchronization.

By default, the event and error info is fed into the [standard stream](https://en.wikipedia.org/wiki/Standard_streams) named `stdout`. You can configure saving logs to files in the agent's [configuration](#agent-config).

By default, the event info is output in text format, whether using the standard output stream or a file; you can, however, change it to [JSON](https://en.wikipedia.org/wiki/JSON) in the agent's configuration.

In the agent's [configuration](#agent-config), you can also configure log export to a {{ cloud-logging-full-name }} [log group](../../../logging/migration-to-monium.md).

Additionally, you can set the following logging conditions in the agent's configuration: