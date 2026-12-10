---
title: Managing Capability Sets in CloudShell
sidebar_label: Capability Sets
---

## Understanding Capability Sets in CloudShell

In Quali's CloudShell environment, user permissions are traditionally governed by roles assigned to user groups, such as system admins, domain admins, regular users, and external users. Each role comes with predefined permissions within specific domains.

### Role-Based Permissions

By default, roles dictate what actions users can perform within CloudShell. These permissions include accessing settings, managing execution servers, handling categories, viewing sandbox data, managing users and permissions, modifying resources and services within blueprints and sandboxes, and more.

### Introducing Capability Sets

However, to provide more granular control over permissions, CloudShell introduces Capability Sets. These sets allow administrators to define specific capabilities that either **ALLOW** or **DENY** actions beyond what roles permit. This flexibility enables organizations to tailor access rights precisely to their operational needs.

### Managing Capability Sets

Capability Sets can be managed through both the CloudShell API and the CloudShell Portal. In the portal, administrators navigate to **MANAGE > Permissions** to create new capability sets. Here, they can associate specific capabilities with these sets, specifying whether each capability is allowed or denied.

### Associating Capability Sets with User Groups

Administrators can then associate these Capability Sets with user groups. If multiple Capability Sets apply to a user group, the system prioritizes the most permissive settings for each capability.

### Available Capabilities

In CloudShell Portal, each capability's description is shown as a tooltip when you build a capability set.

| Capability | Description |
| --- | --- |
| `VIEW_SETTINGS` | Access to the Manage page in CloudShell Portal. |
| `VIEW_EXECUTION_SERVERS` | Access to Manage/Execution Servers, to monitor execution servers. |
| `VIEW_CATEGORIES` | Access to Manage/Categories. |
| `VIEW_SANDBOX_DATA` | Access to sandbox data in CloudShell Portal. |
| `MANAGE_USERS_PERMISSIONS` | Ability to manage Capability Sets and Roles. |
| `ADD_REMOVE_BLUEPRINT_RESOURCE` | Add or remove resources from blueprints. |
| `ADD_REMOVE_SANDBOX_RESOURCE` | Add or remove resources from sandboxes. |
| `ADD_REMOVE_BLUEPRINT_ABSTRACT_RESOURCE` | Modify abstract resources in blueprints. |
| `ADD_REMOVE_SANDBOX_ABSTRACT_RESOURCE` | Modify abstract resources in sandboxes. |
| `ADD_REMOVE_BLUEPRINT_SERVICE` | Add or remove services from blueprints. |
| `ADD_REMOVE_SANDBOX_SERVICE` | Add or remove services from sandboxes. |
| `ADD_REMOVE_SANDBOX_ROUTE_CONNECTION` | Add or remove routes in sandboxes. |
| `SHARE_UNSHARE_SANDBOX_RESOURCE` | Share or unshare resources in sandboxes. |
| `UNSOLVE_SANDBOX_ABSTRACT` | Modify abstract matches in sandboxes. |
| `MOVE_RESOURCE` | Move sub-resources to a different resource, or change the resource path. |
| `SET_SANDBOX_START_TIME` | Set the start time for sandboxes. |
| `SET_SANDBOX_END_TIME` | Set the end time for sandboxes. |
| `UPDATE_WORK_ORDER` | Make changes to work orders. |
| `VIEW_WORK_ORDER` | View work orders within sandboxes. |
| `VIEW_ALL_SANDBOXES` | View all sandboxes in the domain, including sandboxes the user does not own, without being able to change them. See [Read-only access to all sandboxes](#view-all-sandboxes). |

### Read-only access to all sandboxes {#view-all-sandboxes}

Use `VIEW_ALL_SANDBOXES` for a service account that monitoring or reporting tools use to read every sandbox in a domain. Available in CloudShell 2026.2.0.66 and later.

1. Create a capability set that allows `VIEW_ALL_SANDBOXES`, and associate it with a user group.
2. Add the group to the domain with **View Only** permissions, and add the service account to the group.

Members of the group can then read all the sandboxes of the domain they're logged in to: through the TestShell API (`GetCurrentReservations`, `GetScheduledReservations`, `GetReservationDetails` and similar methods) and through the Sandbox REST API. They can't extend, end or change a sandbox, add permitted users, or run commands.

Capability sets are normally ignored in domains where a group is View Only. `VIEW_ALL_SANDBOXES` is the exception, because it grants read access only.

## Conclusion

Capability Sets in CloudShell provide a powerful tool for fine-tuning user permissions, ensuring that organizations can manage access rights precisely according to their operational requirements. By allowing specific overrides to role-based permissions, Capability Sets empower administrators to tailor operations to their organization's needs.
