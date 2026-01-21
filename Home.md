# NetBox Cisco Support Plugin

Welcome to the NetBox Cisco Support Plugin documentation!

This plugin displays [Cisco Support](https://developer.cisco.com/docs/support-apis/) information directly in [NetBox](https://netbox.dev/) Device detail pages, including product details, End-of-Life dates, security advisories, bugs, and software recommendations.

## Quick Links

- [Installation](Installation)
- [Configuration](Configuration)
- [Cisco API Setup](Cisco-API-Setup)
- [Troubleshooting](Troubleshooting)
- [Changelog](https://github.com/sieteunoseis/netbox-cisco-support/blob/main/CHANGELOG.md)

## Features

### Product Information
- **Serial Number Lookup**: Automatically looks up product details by device serial number
- **Product Details**: Displays PID, product name, series, category, and orderable status
- **Support Page Link**: Direct link to Cisco product support page

### Coverage Status
- **Contract Coverage**: Shows if device is covered under a service contract
- **Warranty Information**: Displays warranty type and end date
- **Visual Indicators**: Color-coded badges for covered/not covered status

### End-of-Life (EoX) Information
- **Key Milestones**: End of Sale, End of Software Maintenance, Last Date of Support
- **Visual Timeline**: Color-coded dates (red for past, yellow for approaching)
- **Migration Path**: Shows recommended replacement product

### Security Advisories (PSIRT)
- **Active Vulnerabilities**: Lists security advisories affecting the product
- **Severity Levels**: Critical, High, Medium, Low with color-coded badges
- **CVE References**: Direct links to CVE details
- **Cisco Advisory Links**: Links to full advisory details

### Bug Information
- **Critical Bugs**: Shows severity 1-3 bugs for the product
- **Bug Details**: Bug ID, headline, severity, and status
- **Bug Search Link**: Direct link to Cisco Bug Search Tool

### Software Recommendations
- **Suggested Releases**: Cisco-recommended software versions
- **Release Details**: Version, release date, and lifecycle status

## Requirements

| Component | Version |
|-----------|---------|
| NetBox | 4.0+ |
| Python | 3.10+ |
| Cisco API Access | Required |

> **Note:** This plugin is developed and tested exclusively on NetBox 4.x. It is **not compatible** with NetBox 3.x due to API and model changes.

## Quick Start

1. Install the plugin:
   ```bash
   pip install netbox-cisco-support
   ```

2. Add to NetBox configuration:
   ```python
   PLUGINS = ['netbox_cisco_support']

   PLUGINS_CONFIG = {
       'netbox_cisco_support': {
           'cisco_client_id': 'your-client-id',
           'cisco_client_secret': 'your-client-secret',
       }
   }
   ```

3. Restart NetBox

4. Navigate to any Cisco device with a serial number and click the **Cisco Support** tab

## Tab Visibility

The "Cisco Support" tab only appears on devices that meet **both** requirements:
1. Device has a **serial number** assigned
2. Device manufacturer matches the `manufacturer_pattern` (default: `cisco`)

## Screenshots

### Device Support Tab
![Cisco Support Tab](https://raw.githubusercontent.com/sieteunoseis/netbox-cisco-support/main/docs/screenshot-device.png)

## Cisco APIs Used

This plugin uses the following Cisco Support APIs:

| API | Purpose |
|-----|---------|
| [Product Information](https://developer.cisco.com/docs/support-apis/#!product-information) | Serial number to product lookup |
| [End of Life (EoX)](https://developer.cisco.com/docs/support-apis/#!eox) | End-of-life milestones |
| [Bug API](https://developer.cisco.com/docs/support-apis/#!bug) | Known bugs by product |
| [PSIRT](https://developer.cisco.com/docs/support-apis/#!psirt) | Security advisories |
| [Software Suggestion](https://developer.cisco.com/docs/support-apis/#!software-suggestion) | Recommended software versions |
| [Serial Number to Info](https://developer.cisco.com/docs/support-apis/#!serial-number-to-information) | Coverage and warranty status |

## Support

- **Issues**: [GitHub Issues](https://github.com/sieteunoseis/netbox-cisco-support/issues)
- **Discussions**: [GitHub Discussions](https://github.com/sieteunoseis/netbox-cisco-support/discussions)

## Related Plugins

- [netbox-catalyst-center](https://github.com/sieteunoseis/netbox-catalyst-center) - Catalyst Center integration for NetBox
- [netbox-graylog](https://github.com/sieteunoseis/netbox-graylog) - Graylog logs in NetBox

## License

This plugin is licensed under the [Apache License 2.0](https://github.com/sieteunoseis/netbox-cisco-support/blob/main/LICENSE).
