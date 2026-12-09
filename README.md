# PAW.EXE website

A static informational site for the Paw Society Discord bot. The bot repository, Discord credentials, and operator dashboard are private. This repository contains the public site files.

## Preview

From the repository root, run `python -m http.server 8000` and open [localhost:8000](http://localhost:8000/). The site uses relative links and needs no build or dependencies.

## Owner review before publication

The Terms and Privacy pages are drafts based on the bot's project README and community and dashboard deployment guides. Those guides describe supported behavior, so verify what the running service actually does before approving the wording.

- Confirm which bot modules, logging categories and destinations, message content settings, creator providers, and private dashboard features are active. Confirm hosting and database providers, locations, and who can access each store.
- Confirm retention for active and departed member records, moderation cases, message content, event and hosting logs, social records and credentials, dashboard records, exports, and backups. Verify how deletion and revocation work across those stores.
- Approve an operator name and a public support and privacy contact route, such as a project inbox. Verify who handles requests, how members and former members can reach them, and how requests are verified and fulfilled. Replace the interim support wording once approved.
- Review both policies, add effective dates, and remove the draft notices when approved. Confirm TikTok approval and supported data flows before describing a production integration or submitting the URLs.

## Publish on GitHub Pages

After owner review and merge, open [repository Pages settings](https://github.com/PersonKorn/paw-exe-website/settings/pages). Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/ (root)**, and save. Wait for the Pages deployment to succeed, then open all four URLs over HTTPS and check the navigation on a phone. Keep the Pages source on the reviewed publishing branch.

| Page | Expected URL |
| --- | --- |
| Home | [personkorn.github.io/paw-exe-website/](https://personkorn.github.io/paw-exe-website/) |
| Terms of Service | [personkorn.github.io/paw-exe-website/terms/](https://personkorn.github.io/paw-exe-website/terms/) |
| Privacy Policy | [personkorn.github.io/paw-exe-website/privacy/](https://personkorn.github.io/paw-exe-website/privacy/) |
| Contact and support | [personkorn.github.io/paw-exe-website/contact/](https://personkorn.github.io/paw-exe-website/contact/) |

See [GitHub's publishing-source guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
