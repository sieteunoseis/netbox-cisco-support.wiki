# Configuration

Add the plugin to your NetBox configuration file (`configuration.py`):

```python
PLUGINS = [
    'netbox_cisco_support',
]

PLUGINS_CONFIG = {
    'netbox_cisco_support': {
        # Required: Cisco API credentials (see Cisco-API-Setup page)
        'cisco_client_id': 'your-client-id',
        'cisco_client_secret': 'your-client-secret',

        # Optional: Manufacturer matching pattern (regex, case-insensitive)
        'manufacturer_pattern': r'cisco',  # Default: r'cisco'

        # Optional: API request timeout in seconds
        'timeout': 30,  # Default: 30

        # Optional: Cache duration for API responses in seconds
        'cache_timeout': 300,  # Default: 300
    }
}
```

## Required Settings

| Setting | Description |
|---------|-------------|
| `cisco_client_id` | Your Cisco API Console Client ID |
| `cisco_client_secret` | Your Cisco API Console Client Secret |

## Optional Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `manufacturer_pattern` | `r'cisco'` | Regex pattern to match device manufacturers (case-insensitive) |
| `timeout` | 30 | API request timeout in seconds |
| `cache_timeout` | 300 | How long to cache API responses (seconds) |

## Tab Visibility

The "Cisco Support" tab appears on devices that meet **both** criteria:

1. Device has a **serial number** assigned
2. Device manufacturer matches the `manufacturer_pattern`

## Environment Variables

For security, use environment variables for credentials:

```python
import os

PLUGINS_CONFIG = {
    'netbox_cisco_support': {
        'cisco_client_id': os.environ.get('CISCO_CLIENT_ID'),
        'cisco_client_secret': os.environ.get('CISCO_CLIENT_SECRET'),
    }
}
```

## Verifying Configuration

Navigate to **Plugins > Cisco Support > Settings** to view current configuration and test the API connection.
