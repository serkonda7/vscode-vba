# Maintainer Docs
Notes useful for maintaining this project.


## Publishing
Pushing a tag publishes to both registries.

### VS Code Marketplace
Uses Trusted Publishing, so there is no token to renew.

The policy is managed at https://marketplace.visualstudio.com/manage > `serkonda7` > Trusted Publishing.
Update it if any of these change:

| Setting | Value |
| --- | --- |
| Repository owner | `serkonda7` |
| Repository | `vscode-vba` |
| Workflow | `ci.yml` |
| Environment | `release` |

### Open VSX
Uses an access token.

- Create a new one at https://open-vsx.org/user-settings/tokens
- Replace in Settings > Secrets > Actions > `OPEN_VSX_PAT`
- Failed actions workflow can safely be rerun
