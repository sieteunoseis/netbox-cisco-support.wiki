# Troubleshooting

## Common Issues

### Tab Not Showing

**Symptoms:** The Cisco Support tab doesn't appear on device pages.

**Causes:**
1. Device doesn't have a serial number
2. Device manufacturer doesn't match `manufacturer_pattern`
3. Plugin not properly installed

**Solutions:**
- Assign a serial number to the device
- Verify the device manufacturer contains "cisco" (or matches your pattern)
- Check the plugin is listed in `PLUGINS`

### "No product data available"

**Symptoms:** Tab appears but shows no product information.

**Causes:**
1. Serial number not recognized by Cisco
2. API credentials invalid
3. Product is too old or not in Cisco database

**Solutions:**
- Verify the serial number is correct and complete
- Check API credentials in Settings page
- Test with a known-good serial number

### Authentication Errors

**Symptoms:** "Invalid client credentials" or "Unauthorized" errors.

**Causes:**
1. Client ID or Client Secret incorrect
2. App deleted from Cisco API Console
3. Credentials expired

**Solutions:**
- Verify credentials in [Cisco API Console](https://apidocs-prod.cisco.com/)
- Regenerate Client Secret if needed
- Check app status in API Console

### API Errors

**Symptoms:** "500 Internal Server Error" or timeout errors.

**Causes:**
1. Cisco API service issues
2. Network connectivity problems
3. Request timeout

**Solutions:**
- Check [Cisco API Status](https://developer.cisco.com/docs/support-apis/)
- Increase `timeout` value in configuration
- Try again later

### No Bugs Displayed

**Symptoms:** Bug cards show "No critical bugs found" when bugs are expected.

**Causes:**
1. Product ID not matched correctly
2. No high-severity bugs exist for this product
3. Bug API access not enabled

**Solutions:**
- The plugin only shows severity 1-3 bugs by default
- Verify Bug API is enabled in your Cisco app
- Check the "Search Bugs on Cisco" link for all bugs

### Stale Data / Cache Issues

**Symptoms:** Data appears outdated.

**Causes:**
1. API responses are cached (default: 5 minutes)

**Solutions:**
- Wait for cache to expire
- Reduce `cache_timeout` in configuration
- Clear Django cache:
  ```bash
  python manage.py shell -c "from django.core.cache import cache; cache.clear()"
  ```

## Checking Logs

### NetBox Container Logs

```bash
docker-compose logs -f netbox
```

### Enable Debug Logging

```python
# In configuration.py
LOGGING = {
    'version': 1,
    'handlers': {
        'console': {'class': 'logging.StreamHandler'},
    },
    'loggers': {
        'netbox_cisco_support': {
            'handlers': ['console'],
            'level': 'DEBUG',
        },
    },
}
```

## Testing API Connection

Navigate to **Plugins > Cisco Support > Settings** and click **Test Connection**.

Or test from Django shell:

```python
from netbox_cisco_support.cisco_client import get_client
client = get_client()
if client:
    result = client.test_connection()
    print(result)
```

## Getting Help

- **Issues:** [GitHub Issues](https://github.com/sieteunoseis/netbox-cisco-support/issues)
- **Cisco API Docs:** [Support APIs](https://developer.cisco.com/docs/support-apis/)
