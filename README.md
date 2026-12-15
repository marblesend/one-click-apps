# MarbleSend one-click app for CapRover

A [CapRover](https://caprover.com) one-click app for [MarbleSend Community](https://github.com/marblesend/marblesend), self-hosted email marketing: contacts and groups, email design, campaigns sent through your own SMTP service, open and click reports.

It installs three services: the application, a worker that runs every minute, and a MariaDB 10.11 database.

## Add this repository to CapRover

1. In your CapRover dashboard open **Apps** and click **One-Click Apps/Databases**.
2. Scroll to **3rd party repositories**, paste `https://marblesend.github.io/one-click-apps` and click **Connect New Repository**.
3. Choose **MarbleSend Community** from the list and follow the steps. The last page shows your setup token and the database values for the setup wizard.

MarbleSend only works over HTTPS: after the app is created, enable HTTPS and force HTTPS for it before opening the setup wizard. Later updates are installed from the Update page inside MarbleSend, not by changing the image version in CapRover.

Documentation: https://marblesend.com/en/docs/

## Contents

- `public/v5/apps/marblesend.yml`: the template.
- `public/v5/logos/marblesend.png`: the icon.
- `site/index.html`: the page shown at the catalog address.
- `scripts/`, `package.json`, `.github/workflows/`: the validation and build tooling from [caprover/one-click-apps](https://github.com/caprover/one-click-apps) (Apache License 2.0, see `LICENSE`). Pushes to `master` validate, build and publish the catalog with GitHub Pages.

```bash
npm ci
npm run validate_apps
npm run formatter
npm run build   # writes ./dist
```
