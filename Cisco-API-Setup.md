# Cisco API Setup

This plugin requires Cisco Support API credentials to fetch product information, EoX dates, bugs, and security advisories.

## Getting API Credentials

1. Go to [Cisco API Console](https://apidocs-prod.cisco.com/)
2. Sign in with your Cisco CCO ID (create one if needed)
3. Click **My Apps & Keys**
4. Click **Register a New App**
5. Fill in application details:
   - **Name**: NetBox Cisco Support Plugin
   - **Description**: Integration for NetBox
   - **OAuth2 Type**: Client Credentials
6. Request access to the following APIs:
   - **Product Information API**
   - **End of Life (EoX) API**
   - **Bug API**
   - **PSIRT (Security Advisory) API**
   - **Software Suggestion API**
7. Submit and wait for approval (usually automatic)
8. Copy your **Client ID** and **Client Secret**

## API Access Levels

| API | Data Provided |
|-----|---------------|
| Product Information | Product name, series, category from serial number |
| End of Life (EoX) | End-of-sale, end-of-support, migration information |
| Bug API | Known bugs by product and software version |
| PSIRT API | Security advisories affecting the product |
| Software Suggestion | Recommended software versions |

## Rate Limits

Cisco APIs have rate limits. The plugin uses caching (default: 5 minutes) to minimize API calls:

| API | Rate Limit |
|-----|------------|
| Most APIs | 10 requests/second |
| Bug Search | 5 requests/second |

## Testing Your Credentials

After configuring the plugin, navigate to **Plugins > Cisco Support > Settings** and click **Test Connection**.

You can also test manually:

```bash
# Get OAuth token
curl -X POST \
  'https://id.cisco.com/oauth2/default/v1/token' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'grant_type=client_credentials&client_id=YOUR_CLIENT_ID&client_secret=YOUR_CLIENT_SECRET'
```

## Troubleshooting

### "Invalid client credentials"
- Verify Client ID and Client Secret are correct
- Check the app hasn't been deleted in Cisco API Console

### "Insufficient scope"
- Request access to the specific API in Cisco API Console
- Wait for API access approval

### "Rate limit exceeded"
- Increase `cache_timeout` in plugin configuration
- Reduce number of simultaneous device tab views

## Links

- [Cisco API Console](https://apidocs-prod.cisco.com/)
- [Cisco Support APIs Documentation](https://developer.cisco.com/docs/support-apis/)
- [API Rate Limits](https://developer.cisco.com/docs/support-apis/#!rate-limiting)
