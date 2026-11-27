# DigitalBridge Project Skeleton

## Overview
This file describes the minimal folder structure and setup steps for a WordPress‑based website that follows the structure you provided.  It can be used as a starting point for a new Git repository.

## Suggested Repository Layout
```
DigitalBridge/            # root of the repo
├── wp-content/           # WordPress core content
│   ├── themes/
│   │   └── digitalbridge-theme/   # custom theme (starter)
│   │       ├── style.css
│   │       ├── functions.php
│   │       ├── header.php
│   │       ├── footer.php
│   │       └── template‑parts/
│   │           └── ...
│   └── plugins/
│       └── elementor-pro/   # Elementor Pro (copy from vendor)
├── wp-config.php         # WordPress configuration
├── .gitignore            # ignore node_modules, uploads, etc.
├── README.md             # this file
├── docs/
│   └── sitemap.md        # sitemap and navigation outline
└── assets/
    ├── images/
    └── css/
```

## Quick Setup Steps
1. **Clone the repo**
   ```bash
   git clone https://github.com/your-org/digitalbridge.git
   cd digitalbridge
   ```
2. **Install WordPress** (if not already present)
   ```bash
   curl -O https://wordpress.org/latest.tar.gz
   tar -xzvf latest.tar.gz
   mv wordpress/* .
   ```
3. **Configure wp-config.php** – copy `wp-config-sample.php` to `wp-config.php` and set database credentials.
4. **Create the custom theme** – copy the `digitalbridge-theme` folder into `wp-content/themes/`.
5. **Install Elementor Pro** – place the plugin folder in `wp-content/plugins/`.
6. **Activate theme and plugins** – log into the admin panel and activate the theme and Elementor Pro.
7. **Create the core pages** – use the Elementor editor to build pages according to the sitemap (Home, About Us, Services, etc.).
8. **Commit and push** – once the structure is ready, commit the changes and push to your remote.

## Next Steps
- Populate each page with placeholder content (see `docs/sitemap.md`).
- Set up SSL, backups, and performance plugins.
- Move on to step 2: creating initial content files.

---

**Tip:** Keep the theme files minimal at first; you can extend them later as design details are finalized.
