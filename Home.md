> Publication note: deployment-specific addresses, identities and paths in this document are example placeholders, not a public service or release-verification evidence.

# Catchplate operator guide

Catchplate lets your scripts, services, agents and CI jobs use provider credentials without receiving those credentials. You save the provider account or key once, give each workload its own Catchplate login, and decide what that workload may do.

This guide is maintained with the application source and published to the
GitHub Wiki. Its versioned pages also work in this repository and a local checkout. See
[Wiki publication status](https://github.com/AndrewMohawk/catchplate/blob/main/docs/wiki-publishing.md)
only if you maintain the documentation.

[Open the Catchplate console](https://catchplate.example.com/) using the homelab sign-in. This is the persistent product instance, not a separate demo. Returning after the rename? Obtain a fresh private client configuration and the new Catchplate CA; old hostnames, downloads and CA trust are not a compatibility route. See the [developer handoff](https://github.com/AndrewMohawk/catchplate/blob/main/docs/developer-quickstart.md#before-you-start) and [rename record](https://github.com/AndrewMohawk/catchplate/blob/main/docs/catchplate-rename.md). Ordinary setup does not require starting a pilot, building the proxy or enrolling a security key. [Instance walkthrough](https://github.com/AndrewMohawk/catchplate/blob/main/docs/operator-demo.md).

**Choose where you are:** [I need to grant access](https://github.com/AndrewMohawk/catchplate/wiki/Getting-started) ·
[I already have the private JSON and CA](https://github.com/AndrewMohawk/catchplate/blob/main/docs/developer-quickstart.md) ·
[My request failed](https://github.com/AndrewMohawk/catchplate/wiki/Troubleshooting). A developer with a working handoff can
skip credential creation and administrator setup entirely.

New to the model? [See how Catchplate works](https://github.com/AndrewMohawk/catchplate/wiki/How-Catchplate-works) through
the setup, request, approval and trust-boundary diagrams.

## The three things you manage

| Section | What belongs here | Example |
| --- | --- | --- |
| **Credentials** | Provider accounts and keys held by Catchplate | A GitHub App installation, Google account or npm token |
| **Clients** | Your workloads, each with an expiring Catchplate proxy token | Issue triage script, inbox worker or release workflow |
| **Permissions** | What one client may do using one credential | Read issues in one repository; publish one named package |

**Set up access** connects those three things in one guided flow. It is an action, not another kind of account. To save a key, choose its provider directly on **Credentials**, paste the key and save. The name and provider settings are prefilled; no client, proxy token or permission is created. A **GitHub App** is a provider credential; it is not a Catchplate client.

## Choose your task

### Set up or administer Catchplate

- [Get your first client working](https://github.com/AndrewMohawk/catchplate/wiki/Getting-started): save a credential, grant access, download the client configuration and check the result.
- [Understand the request path](https://github.com/AndrewMohawk/catchplate/wiki/How-Catchplate-works): see where credentials, client tokens, permissions, CA trust, approval and audit fit.
- [Add or connect a provider](https://github.com/AndrewMohawk/catchplate/wiki/Credentials-and-providers): GitHub App/PAT, Google, npm, X, Alchemy, custom keys and AWS/ECR.
- Follow a worked setup: [GitHub App](https://github.com/AndrewMohawk/catchplate/wiki/GitHub-App-setup), [Google/X OAuth](https://github.com/AndrewMohawk/catchplate/wiki/OAuth-provider-setup), or [custom Bearer/header API](https://github.com/AndrewMohawk/catchplate/wiki/Custom-API-credentials).
- [Choose and restrict permissions](https://github.com/AndrewMohawk/catchplate/wiki/Permissions-and-policies): provider presets, exact API paths, optional filtering and publishing hours.
- [Set the proxy address and trust its CA](https://github.com/AndrewMohawk/catchplate/wiki/Proxy-and-CA): client settings, destination review and provider application configuration.
- [Configure alerts or inspect activity](https://github.com/AndrewMohawk/catchplate/wiki/Notifications-and-audit): separate action alerts and audit delivery.
- [Rotate, reauthorize or remove access](https://github.com/AndrewMohawk/catchplate/wiki/Operations-and-maintenance): day-two operations without recreating everything.

### Use Catchplate from your code or agent

- [Run your first permitted read](https://github.com/AndrewMohawk/catchplate/blob/main/docs/developer-quickstart.md): check the handoff, prepare one example once, then run it with the private config.
- [Run an existing library or CI job](https://github.com/AndrewMohawk/catchplate/wiki/Clients-and-recipes): use the administrator-provided private client configuration with Node.js, Python, Go, curl, npm or GitHub Actions. You do not need the provider key.
- [Connect an MCP-capable agent](https://github.com/AndrewMohawk/catchplate/wiki/Clients-and-recipes#connect-an-mcp-capable-agent): select downloaded permissions for the local stdio server without exporting provider keys.
- [Fix a failed or uncertain operation](https://github.com/AndrewMohawk/catchplate/wiki/Troubleshooting): expired tokens, unavailable providers, TLS problems and saved-state recovery.
- [Check supported features and terminology](https://github.com/AndrewMohawk/catchplate/wiki/Capability-matrix-and-glossary).

## What a successful setup means

**Saved credential → saved permission → policy active → client request succeeded** are separate checkpoints. Saving a key is usually not a provider test. A loaded policy is not proof that a client can reach the proxy or that its provider account has permission. Finish with the intended client request and its recorded outcome in **Audit log**.

Available controls depend on the instance's configured providers, destinations and compatible proxy capabilities. A recipe in the repository is not a preconnected account. The ordinary instance trusts its administrator and uses local encrypted custody: someone with full host control can bypass its controls. Optional [host-trusted request review](https://github.com/AndrewMohawk/catchplate/wiki/Permissions-and-policies#optional-host-trusted-approval) is deployed in this same app and passed connected synthetic-provider checks; existing permissions remain unchanged. Individual-request review shows metadata/body hash, not body contents. The separate [ECR workflow](https://github.com/AndrewMohawk/catchplate/wiki/Clients-and-recipes#aws-ecr-publication) reviews an entire staged image before explicit publication. Real-provider use and future TEE-backed enforcement remain separate; host review does not establish hardware custody.

This guide covers operator and developer tasks. For implementation and acceptance status, use the [project tracker](https://github.com/AndrewMohawk/catchplate/blob/main/docs/project-completion.md), [current UI source](https://github.com/AndrewMohawk/catchplate/blob/main/catchplate/operator_demo_web/index.html), and [deployment runbook](https://github.com/AndrewMohawk/catchplate/blob/main/docker/catchplate-operator-demo/README.md). Older engineering documents may retain historical UI names such as “Applications” or “Accounts and keys”; this guide calls them **Clients** and **Credentials**.
