---
title: How to remove a user from a community
description: In this tutorial, you will learn how to remove a user from a community in {{ ml-platform-name }}.
alternate:
  - href: en/datasphere/operations/community/delete-user.md
    type: text/markdown
    title: Markdown version
---

# Removing a user from a community

{% note info %}

You can only remove a user if you have the `datasphere.communities.admin` role in the community.

{% endnote %}

1. {% include [ui-find-community](../../../_includes/datasphere/ui-find-community.md) %}
1. Select the community to remove a user from.
1. Go to the **Members** tab.
1. Click ![image](../../../_assets/console-icons/ellipsis.svg) next to the user and select **Remove**.
1. Click **Confirm**.
1. If you used a link to add this user, recreate it:
    * Click **Add member**.
    * At the bottom of the window that opens, click **Recreate invite link** ⟶ **Recreate link**.
