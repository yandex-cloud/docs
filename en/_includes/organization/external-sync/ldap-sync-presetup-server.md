1. Create a user account your agent will use to run synchronization.
1. Grant this account the permissions required to read user info and modify user passwords (password hashes).

    Depending on your directory service, the way you assign permissions and their names may vary. In some cases, additional privileges may also be required. For more information on required permissions, see the relevant guides for your directory service.
1. Optionally, if using password writeback, depending on your directory service, e.g., [FreeIPA](https://www.freeipa.org/) and [ApacheDS™](https://directory.apache.org/apacheds/), create a dedicated service account authorized to reset user passwords without forcing users to change them on their first login. For more information, refer to your directory service guides.
1. On the LDAP server, open the network ports for incoming traffic from the IP address of the server hosting {{ ad-sync-agent }}:

    {% include [ldap-sync-ports](./ldap-sync-ports.md) %}
