# Installation

## Requirements

| Component | Version |
|-----------|---------|
| NetBox | 4.0+ |
| Python | 3.10+ |
| Cisco API Credentials | From [Cisco API Console](https://apidocs-prod.cisco.com/) |

## From PyPI (Recommended)

```bash
pip install netbox-cisco-support-api
```

> **Note:** The package name on PyPI is `netbox-cisco-support-api` (with `-api` suffix).

## From Source

```bash
git clone https://github.com/sieteunoseis/netbox-cisco-support.git
cd netbox-cisco-support
pip install .
```

## Docker Installation

Add to your NetBox Docker requirements file:

```bash
# requirements-extra.txt
netbox-cisco-support-api
```

Or for development, mount the plugin directly:

```yaml
# In docker-compose.override.yml
volumes:
  - /path/to/netbox-cisco-support:/opt/netbox/netbox/netbox_cisco_support
```

## Post-Installation

After installing:

1. Add the plugin to your NetBox configuration (see [Configuration](Configuration))
2. Set up Cisco API credentials (see [Cisco API Setup](Cisco-API-Setup))
3. Restart NetBox
4. Navigate to any Cisco device with a serial number and click the **Cisco Support** tab

## Upgrading

```bash
pip install --upgrade netbox-cisco-support-api
```

Then restart NetBox.

## Verifying Installation

Check that the plugin is loaded:

```python
# From Django shell (python manage.py shell)
from netbox_cisco_support import __version__
print(__version__)
```
