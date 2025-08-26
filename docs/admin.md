Admin.php Function Documentation

AdminMain

```php
function AdminMain(): void
```

The main admin handling function that initializes basic context for the admin center and routes execution to relevant admin sections. Falls back to showing the admin home page if no valid section is specified.

AdminHome

```php
function AdminHome(): void
```

Main administration section that prepares data for the administration front page. Requires one of the following permissions:

· moderate_forum
· manage_membergroups
· manage_bans
· admin_forum
· manage_permissions
· manage_attachments
· manage_smileys
· manage_boards
· edit_news
· send_mail

DisplayAdminFile

```php
function DisplayAdminFile(): void
```

Retrieves admin information files from Simple Machines' resources.

AdminSearch

```php
function AdminSearch(): void
```

Coordinates and distributes search-related functionality within the admin panel.

AdminSearchInternal

```php
function AdminSearchInternal(): void
```

Performs complex but efficient internal searches within the administration system.

Integration Hooks:

· integrate_admin_search

AdminSearchMember

```php
function AdminSearchMember(): void
```

Redirects to member management functionality. This function acts as a pass-through to ViewMembers().

AdminSearchOM

```php
function AdminSearchOM(): void
```

Provides interface for searching Simple Machines' online documentation and help resources.

AdminLogs

```php
function AdminLogs(): void
```

Handles log management by determining which specific log to load and display.

Integration Hooks:

· integrate_manage_logs

AdminEndSession

```php
function AdminEndSession(): void
```

Terminates admin sessions, requiring re-authentication for subsequent access to the Admin Control Panel (ACP).
