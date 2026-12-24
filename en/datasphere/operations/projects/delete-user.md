---
title: How to remove a user from a project
description: In this guide, you will learn how to remove a user from a project in {{ ml-platform-name }}.
alternate:
  - href: en/datasphere/operations/projects/delete-user.md
    type: text/markdown
    title: Markdown version
---

# Removing a user from a project

{% note info %}

You can only remove a user if you have the `datasphere.community-projects.admin` role in the project or the `datasphere.communities.admin` role in the project community.

{% endnote %}

1. {% include [include](../../../_includes/datasphere/ui-find-project.md) %}
1. Go to the **Members** tab.
1. Click ![image](../../../_assets/console-icons/ellipsis.svg) next to the user and select **Remove**.
1. Click **Confirm**.
1. If you used a link to add this user, recreate it:
    * Click **Add member**.
    * At the bottom of the window that opens, click **Recreate invite link** ⟶ **Recreate link**.
