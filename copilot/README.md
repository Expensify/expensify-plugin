# Expensify plugin for Microsoft 365 Copilot

This folder is the Microsoft 365 Copilot plugin package for Expensify. It connects Copilot to the Expensify MCP server (`/mcp`) with OAuth and adds four skills. You build it with the [Microsoft 365 Agents Toolkit CLI](https://learn.microsoft.com/en-us/microsoft-365/developer/overview-m365-agents-toolkit) (`atk`).

## Layout

| Path | Purpose |
|---|---|
| `appPackage/manifest.json` | App manifest. It reads the server URL, display name, and OAuth registration ID from the environment file. |
| `appPackage/skills/` | The skills Copilot can use. `spend-brief` and `flux-analysis` mirror the Claude skills in `../skills/`. `find-report` and `approval-queue` are Copilot-only. |
| `m365agents.yml` | `atk provision` steps: create the Teams app, register OAuth, build the package, publish the title. |
| `env/.env.<name>.template` | The settings for each environment. |

## Environments

| Environment | Server | Display name | Use |
|---|---|---|---|
| `dev` | A local VM behind an ngrok tunnel | Expensify Dev | Test server changes with the package. |
| `staging` | `https://staging.expensify.com` | Expensify Staging | Test after a server change reaches staging. Never submitted. |
| `production` | `https://www.expensify.com` | Expensify | The package submitted to Microsoft. |

## Set up an environment

1. Copy the template, for example `cp env/.env.dev.template env/.env.dev`. For `dev`, set `MCP_BASE_URL` to your tunnel URL.
2. Create `env/.env.dev.user` with the line `SECRET_MCP_DA_OAUTH_CLIENT_SECRET_EXPENSIFY=thereisnone`. The server treats Microsoft as a public OAuth client and uses PKCE, so the secret is a placeholder.
3. Sign in with `atk auth login m365`.
4. Run `atk provision --env dev --interactive false`. This creates the Teams app and the OAuth registration, then publishes the title to your Microsoft 365 account. It writes the generated IDs into `env/.env.dev`. Do not commit that file.

If `atk provision` fails with `self-signed certificate in certificate chain`, your network re-signs TLS. Set `NODE_EXTRA_CA_CERTS` to the path of your network's root certificate file for that command.

## Build the package

1. Run `atk package --env production`.
2. Run `atk validate --env production`.
3. The zip is `appPackage/build/appPackage.production.zip`.

## Test a change

Connect to the "Expensify Dev" or "Expensify Staging" plugin in Copilot, sign in to Expensify through the OAuth page, and ask questions that use each skill and tool. A server change reaches every MCP client, so it needs no package change. A skill change needs a new `atk provision` for the environment you test in.
