# Batch Folder Color and Icon documentation

A small, independent documentation project for Batch Folder Color and Icon by 3thousand30. The privacy policy is the main document, with a short overview and support page.

## Read locally

Open [the overview](site/index.html) or [the privacy policy](site/privacy/index.html) directly in a browser. There is no build step, JavaScript, dependency installation or development server requirement.

Optional HTTP preview from this project directory:

```powershell
python -m http.server 4318 --bind 127.0.0.1 --directory site
```

## Project map

| Location | Purpose |
| --- | --- |
| `site/index.html` | Product overview and quick start |
| `site/privacy/index.html` | Privacy policy |
| `site/support/index.html` | Support contact and safe reporting guidance |
| `site/assets/` | Shared stylesheet and owner-approved Batch Folder Color and Icon logo |
| `.github/workflows/pages.yml` | Manually triggered GitHub Pages deployment |
| `Helpers/` | Research, local browser profiles, previews and verification reports |

Only `site/` is uploaded by the deployment workflow. The app source, local helpers, build caches and recovery fixtures are outside the published content.

## Store product

Owner-supplied Store ID: `9MVQZQ55W9DT`. [Microsoft Store product page](https://apps.microsoft.com/detail/9MVQZQ55W9DT). Windows protocol: `ms-windows-store://pdp/?productid=9MVQZQ55W9DT`. The supplied Partner Center identity names the Store product Batch File Color and Icon, while the app currently uses Batch Folder Color and Icon. Resolve display-name alignment before release. Store availability has not been verified. Technical packaging values are maintained separately in the app project's release record.

## Publication

Repository: [3thousand30/folderglam-docs](https://github.com/3thousand30/folderglam-docs). GitHub Pages serves the three static pages at these addresses:

- Documentation: `https://3thousand30.github.io/folderglam-docs/`
- Privacy: `https://3thousand30.github.io/folderglam-docs/privacy/`
- Support: `https://3thousand30.github.io/folderglam-docs/support/`

To publish an update, push the reviewed documentation to `main`, run **Publish documentation** in GitHub Actions, and verify all three public pages. The workflow does not publish automatically on push. Only `site/` is deployed.

The overview covers the 256-icon collection, search, categories, independent icon colors, batch styling and recovery. Its genuine picker screenshot comes from the current native app. Support and privacy use `hello@3thousand30.com`.

## Maintaining the policy

The policy describes the current Windows app's actual local storage and processing. Review it when changing file access, settings, recovery history, networking, diagnostics, support handling or hosting. Update the displayed policy date when its substance changes. Supporting source references are in `Helpers/Research/privacy-policy-evidence.md`.
