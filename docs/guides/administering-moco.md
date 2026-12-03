---
sidebar_label: Administering Moco
sidebar_position: 9
---

# Administering Moco from the console

The Moco Console has an **Admin** section for platform administrators. It appears in the sidebar
when your account's type is `admin`, and has two pages:

- **Users**: every user account on the deployment, and each account's type.
- **Administrators**: the members of the global administrator role, `moco:admin`.

## Account type vs. administrator role

These two settings do different things:

| | What it controls | Where to change it |
|---|---|---|
| **Account type** (`user`, `premium`, `service`, `admin`, `system`) | What the account *is*. Workflows can read it as `__user_info__.account_type`, some activities require `premium` or `admin`, and `admin` shows the console's Admin section | Users page |
| **`moco:admin` membership** | What the account *may do*. Members hold every privilege in every namespace, including managing users and administrators | Administrators page |

An account with type `admin` that is not a member of `moco:admin` sees the Admin section, but
every action on it is refused. To make someone a full administrator, add them on the
Administrators page. The **Also set the account type to admin** option does both steps in one go.

## Browsing users and changing an account type

1. Open **Admin → Users**.
2. Narrow the list with the search box (matches user ID, display name or email), the status
   filter or the type filter. Use **Load more** at the bottom of the list for the next page.
3. Click the pencil on a row, pick the new type and click **Change type**.

Some rows cannot be retyped:

- **Your own account.** An administrator cannot demote themselves.
- **`system` accounts.** These are built-in principals, and no account can be given type
  `system`.

A type change reaches the user's running workflows once the server's authentication cache
refreshes, which takes about 30 seconds by default.

## Managing administrators

1. Open **Admin → Administrators**.
2. Click **Add administrator**. Choose a user (suggestions appear as you type) or a group. You
   can add a user who has never signed in by entering their user ID.
3. To revoke administrator rights, click the trash icon on a row and confirm. The revocation
   takes effect immediately. The account's type does not change; change it on the Users page if
   you also want to hide the Admin section.

The last user member of `moco:admin` cannot be removed, so the platform always keeps at least one
administrator.

## Doing the same from a workflow or the API

Both pages are built on system workflows that you can call yourself, for example with
`moco run` or `POST /api/workflow/execute`:

| Workflow | Operators | Required privilege |
|---|---|---|
| `sys.user` | `list` (inputs `search`, `status`, `account_type`, `limit`, `offset`), `set_account_type` (inputs `user_id`, `account_type`) | `moco:manage_users` |
| `sys.admin.role.member` | `list`, `add` (`user_id` or `group_id`), `remove` (`member_id`, `user_id` or `group_id`) | `moco:manage_admins` |

Members of `moco:admin` hold both privileges.

Namespace roles are managed per namespace (namespace page → **Roles**) and cannot reach the
global role: a namespace manager can only edit roles and grant privileges inside their own
namespace.
