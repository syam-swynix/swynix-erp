# SwynixERP - Customized ERPNext

Custom ERPNext distribution with Swynix-specific modifications and enhancements.

## Overview
This is a customized version of ERPNext tailored for SwynixERP ecosystem with integrated modules and specific business workflows.

## Integrated Modules
- **HRMS** (v15.x) - Human Resource Management System
- **Insights** (v3.x) - Business Intelligence and Analytics
- **Swynix Theme** (v1.0.0) - Custom UI/UX Theme

## Installation

### Prerequisites
- Frappe Framework v15.x
- Python 3.10+
- Node.js 18+
- MariaDB 10.6+

# Install Bench CLI
sudo pip3 install frappe-bench      (used pip3)
bench --version                     (Verify installation)

#Initialize Bench
bench init swynix-bench --frappe-branch version-15 (using version 15 because all other apps are version 15)
cd swynix-bench

# Create New Site
bench new-site swynix.local   (can use anyother site name)
-it will ask for password enter them

#Add site to local-host
bench --site swynix.local add-to-hosts
#Turn on developer mode
bench --site swynix.local set-config developer_mode 1
### Get SwynixERP Apps
```bash
# Get ERPNext
bench get-app https://github.com/syam-swynix/erpnext.git

# Get HRMS
bench get-app https://github.com/syam-swynix/hrms.git

# Get Insights
bench get-app https://github.com/syam-swynix/insights.git

# Get Swynix Theme
bench get-app https://github.com/syam-swynix/swynix_theme.git
```

### Install on Site
```bash
bench --site swynix.local install-app erpnext
bench --site swynix.local install-app hrms
bench --site swynix.local install-app insights
bench --site swynix.local install-app swynix_theme
```

## Module Versions
| Module | Version | Repository |
|--------|---------|------------|
| ERPNext | 15.x | syam-swynix/erpnext |
| HRMS | 15.x | syam-swynix/hrms |
| Insights | 3.x | syam-swynix/insights |
| Swynix Theme | 1.0.0 | syam-swynix/swynix_theme |

## Features
- Complete ERP solution (Accounting, Inventory, Manufacturing, etc.)
- Integrated HR Management
- Business Intelligence & Analytics
- Custom Swynix branding

## Documentation
- [ERPNext Official Docs](https://docs.erpnext.com)
- [Frappe Framework Docs](https://frappeframework.com)

#Troubleshooting: If any app installation fails:
- Clear cache and retry
bench --site swynix.local clear-cache
bench --site swynix.local install-app <app-name> --force

#Start Development Server
bench start

#Access Your Site
http://swynix.local:8000/    (in place of swynix.local yur site_name & in port your port number)
## License
GNU General Public License v3.0

## Support
Create issues on respective repositories for support.
