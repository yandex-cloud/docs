---
title: Syncing users and groups with external directory services in {{ org-full-name }}
description: Syncing users, groups, passwords, and their attributes from {{ microsoft-idp.ad-short }} and LDAP-compatible directories with {{ org-full-name }}.
alternate:
  - href: en/organization/concepts/sync-external/index.md
    type: text/markdown
    title: Markdown version
---

# Syncing users and groups with external directory services


If your company uses a directory service for user management and you want to grant your users access to {{ yandex-cloud }}, you do not need to create accounts for them manually. Instead, you can [sync](../../operations/sync-external/index.md) the users and groups created in your company’s directory with {{ org-full-name }}.

{% include [ad-sync-userpoolonly-notice](../../../_includes/organization/external-sync/ad-sync-userpoolonly-notice.md) %}

User and group synchronization is handled by a dedicated utility, the _{{ ad-sync-agent }} synchronization agent_. You can run it on any [Linux](https://en.wikipedia.org/wiki/Linux) or [Windows](https://en.wikipedia.org/wiki/Microsoft_Windows) server. The synchronization schema, synced attributes, and agent settings will vary depending on your directory service and the host OS.

{{ org-full-name }} supports synchronization with the following types of directory services:

* [{{ microsoft-idp.ad-full }}](./ad-sync.md)
* [LDAP-compatible directories](./ldap-sync.md)