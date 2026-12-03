---
title: "GitHub Security Configurations for Public and Private Repositories (and Why Dependabot Made Me Do It)"
date: "2026-12-03"
slug: github-security-configurations-for-public-and-private-repositories
tags: [ github,security,devops ]
image: img/posts/github-security-configurations-for-public-and-private-repositories.jpg
aliases: [ /keep-dependabot-alerts-on-for-inactive-repositories/ ]
---

# GitHub Security Configurations for Public and Private Repositories (and Why Dependabot Made Me Do It)

(image by [pexels](https://www.pexels.com/))

## Introduction

Every GitHub organisation has quiet repositories: the small site that just works, the internal tool nobody has touched in a year. Quiet does not mean safe. Their dependencies still get CVEs, and **Dependabot alerts are often the only thing watching them.**

In November 2026 GitHub [announced](https://blog.github.com/changelog/2026-11-10-dependabot-alerts-will-pause-on-inactive-repositories/) that, from **8 December 2026**, it turns off Dependabot alerts on repositories with no activity in the past year. That is exactly the set of repositories where I need the alerts most.

So I opened the security settings of the organisation to find a fix, and I found a bigger problem: a mix of configurations that had grown over the years, nothing enforced, and some repositories with no security configuration at all. This post is about the fix: **one enforced security configuration for public repositories and one for private repositories**, applied to every repository, today's and tomorrow's.

## What GitHub changes

If a repository has no activity for a year, GitHub turns off its Dependabot alerts and archives the existing ones. Activity means only:

- a push to any branch or tag,
- creating the repository,
- turning on Dependabot alerts.

Pull requests, issues and Actions runs do not count. The way out, also from the changelog: repositories covered by an **enforced security configuration that enables Dependabot alerts** keep their alerts.

## What I found

Security configurations live under Organization settings → Advanced Security → Configurations. My organisation had three:

- **GitHub recommended**, GitHub's own. You cannot edit or enforce it.
- **Legacy**, created by GitHub from the old organisation settings, and the default for new private repositories.
- One for public repositories, attached to exactly one repository.

All three turned Dependabot alerts on, none was enforced, and many repositories had no configuration at all. If your organisation is a few years old, I bet your page looks similar.

## How security configurations work

A [security configuration](https://docs.github.com/code-security/how-tos/secure-at-scale/configure-organization-security/establish-complete-coverage/create-custom-configuration) is a set of security settings that you define once and attach to repositories. Three things took me a while to understand:

1. **Each feature is Enabled, Disabled or Not set.** Not set means that the configuration does not touch that feature.
2. **Enforcement locks only what you set.** Repository owners cannot change Enabled or Disabled features, but they can still change the Not set ones. So an enforced Disabled locks a feature off everywhere: **use Enabled for what you require, and Not set for everything else.**
3. **A repository has exactly one configuration.** You cannot stack them.

## One configuration per visibility

GitHub prices the features by visibility. Secret scanning, push protection and code scanning are free on public repositories and paid on private ones. Dependabot is free on both. So I use two configurations:

| Feature | Public | Private | Why |
|---|---|---|---|
| Dependency graph, Dependabot alerts, Security updates | Enabled | Enabled | Free everywhere |
| Secret Protection (secret scanning, push protection) | Enabled | Not set | Free on public, paid on private |
| Code scanning default setup | Not set | Not set | Conflicts with repositories that have their own CodeQL workflow |
| Policy | Enforce for repository owners | Enforce for repository owners | Keeps the alerts on through the pause |
| Default for new repositories | Public | Private and internal | Covered from day one |

## Set it up

For the private configuration I edited "Legacy", because it was already the default for private repositories, and renamed it. A name that says "old, don't use" is wrong for the policy that now covers every private repository.

On the edit page, "Secret Protection" and "Code Security" are section headers with one dropdown each; there is no dropdown next to "Secret scanning" itself. Set the section dropdowns first, then check that the three rows under **Dependency scanning** still say Enabled.

About code scanning: default setup and an advanced CodeQL workflow (a `codeql.yml` in the repository) cannot run together, and attaching a configuration with default setup Enabled to such a repository fails. If none of your public repositories has its own CodeQL workflow, turn default setup on: it is free there.

## Attach every repository

Enforcement only affects the repositories attached to a configuration. When I saved the public one, it applied to exactly **one** repository. So, on the Repositories tab of the same page:

1. Filter by visibility **public**, select all, Apply configuration → the public one.
2. Filter by visibility **private**, select all, Apply configuration → the private one.

Read the summary before you click Apply: it warns you about paid licences.

## Check the result

On the Repositories tab, every repository must show one of your two configurations, and "GitHub recommended" must have none left. For a scripted check, the API returns the [configuration of a repository](https://docs.github.com/en/rest/code-security/configurations#get-the-code-security-configuration-associated-with-a-repository) with its `enforcement`, and the [vulnerability alerts endpoint](https://docs.github.com/en/rest/repos/repos#check-if-vulnerability-alerts-are-enabled-for-a-repository) answers `204` when Dependabot alerts are on.

## Things to keep in mind

- **Expect a wave of alerts.** Repositories that had alerts off get scanned right away. The vulnerabilities are not new; they were there all along.
- **Private repositories still have no secret scanning.** A scanner in CI, such as [Gitleaks](https://github.com/gitleaks/gitleaks), closes most of that gap for free.
- **Defaults cover only new repositories.** Attach transferred repositories by hand, and check the configuration after a visibility change.
- **Archived repositories get no Dependabot alerts.** If one still runs in production, nothing watches it.

## Conclusion

The Dependabot pause was a good excuse to fix security for the whole organisation. Two enforced configurations, one per visibility, give every repository what GitHub offers for free and keep the alerts on, busy or quiet.

And once the alerts are flowing, make sure somebody actually reads them.
