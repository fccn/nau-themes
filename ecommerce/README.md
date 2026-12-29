NAU Themes for Ecommerce
=============================

This directory contains a NAU theme for the Open edX Ecommerce.

The full documentation about theming the Open edX Ecommerce can be found directly on Ecommerce
repository, link:
https://github.com/openedx/ecommerce/blob/open-release/nutmeg.master/docs/theming.rst

This file contains further instructions or specific information related to NAU theme.

## Settings
To configure nau theme you need to do this configuration.

Configure the settings: 
- `ENABLE_COMPREHENSIVE_THEMING`
- `COMPREHENSIVE_THEME_DIRS`
- `DEFAULT_SITE_THEME`

Example:
```python
ENABLE_COMPREHENSIVE_THEMING = True
COMPREHENSIVE_THEME_DIRS = ['/edx/app/edx-themes/ecommerce/']
DEFAULT_SITE_THEME = 'nau'
```

The theme loads the NAU Google Tag Manager, the same container as the LMS, on every page that extends
`edx/base.html`: the learner pages (basket, receipt, payment and checkout errors, 404, 500) and some staff tools
(courses, coupons, enterprise and program offers). It reads these settings, which the `google_tag_manager_config`
plugin of [nau-tutor-configs](https://github.com/fccn/nau-tutor-configs) sets:

```python
NAU_GOOGLE_TAG_MANAGER_ID = 'GTM-XXXXXXX'  # empty to not load Google Tag Manager
NAU_GOOGLE_TAG_MANAGER_ENVIRONMENT = '&gtm_auth=...&gtm_preview=...&gtm_cookies_win=x'  # can be empty
```

[fccn/ecommerce](https://github.com/fccn/ecommerce) defines both as empty strings since
https://github.com/fccn/ecommerce/pull/5, so without the plugin the pages are rendered without Google Tag Manager.
With an older fccn/ecommerce, the pages fail to render if the settings are missing.

## Compiling Theme Sass
To build the NAU theme on ecommerce, you need to run this command inside the `ecommerce` container.

```bash
python manage.py update_assets --themes nau
```
