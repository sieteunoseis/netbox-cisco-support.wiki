# Permissions

*Added in v1.0.10*

The settings page is protected by a custom Django permission. Only users with the `configure_ciscosupport` permission can view the **Configuration** menu item and access the settings page. Plugin data tabs on device pages are unaffected.

## Permission Details

| Permission String | Description |
|-------------------|-------------|
| `netbox_cisco_support.configure_ciscosupport` | Can configure Cisco Support plugin settings |

## Access Behavior

| User Type | Settings Page | Cisco Support Tab |
|-----------|--------------|------------------|
| Superuser | Full access | Visible |
| User with permission | Full access | Visible |
| Regular user | Hidden (403) | Visible |

## Granting Access

### Option 1: Superuser
Django superusers automatically bypass all permission checks. No explicit permission assignment needed.

### Option 2: Object Permission
Create a NetBox Object Permission at **Admin > Permissions**:

1. **Name**: e.g., "Plugin Settings Access"
2. **Actions**: No specific actions required (permission is checked by string, not CRUD)
3. **Assign to group**: Add users to a group, then assign the permission to that group

## Migration

When upgrading to v1.0.10, run migrations to register the new permission:

```bash
python manage.py migrate netbox_cisco_support
```
