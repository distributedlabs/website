+++
title = "Software factories for WordPress"
description = "How a WordPress agency can stop starting every project from scratch: a shared starter, versioned components, a quality pipeline and AI agents working inside the process."
date = 2026-12-02
slug = "software-factories-for-wordpress"

[extra]
cover = "images/blog/factory.svg"
category = "Engineering for agencies"
author = "Victor Castell"
+++

From 2009 to 2013 I was co-founder and CTO of Season, an agency. We built a lot of WordPress and Drupal, plus Rails applications, for clients like BMW Premium Selection, Autoscout24, DDB, BBDO and Ogilvy. The problem we had back then is the same one I still see in a lot of agencies: every new project starts almost from zero.

In a WordPress agency it usually looks like this: a different base theme on every project, a set of plugins that depends on who builds the site, a server configured by hand and a deploy that "works on my machine". The talent is there. What fails is how the team handles repetition.

<!-- more -->

You know the result: budgets that drift, sites only their author understands, updates everyone is scared of, and a team putting out fires instead of building.

A software factory exists to fix exactly that. It's not a tool you buy, it's a way of organising the work so that project number fifty costs a lot less than the first one and ships with fewer mistakes. Here I explain what it is, why it fits WordPress so well and how I'd set one up in an agency, with an example from start to finish.

## What a software factory is

It's a system that turns requirements into working software in a repeatable, measurable way, with consistent quality. It has four parts: reusable assets, defined processes, automation and metrics.

The idea comes from manufacturing. A car factory doesn't design a new engine for every model. It starts from platforms and standard parts and saves its talent for what makes the car different. Software works the same way: the creative effort goes into what's unique to the client and the rest comes off the assembly line.

It often gets confused with other things:

- a base theme or a template is an asset. The factory includes it, but it also defines how it gets updated, tested and deployed.
- a framework solves part of the code. The factory covers the whole cycle, from brief to maintenance.
- good practices in a wiki get forgotten. In a factory they live inside pipelines, templates and automated checks that always run.

My test for whether an agency has one is simple: a new developer creates a project with the right configuration on day one, without asking anyone. If that happens, they have a factory; if not, what they have is documentation.

## Why WordPress (and why agencies)

I think WordPress is where a factory pays back the most for every hour you put in, for three reasons.

The first is that the work repeats a lot. Corporate sites, WooCommerce shops, landing pages and microsites with very similar structures, and underneath a huge common core: security, performance, technical SEO, accessibility, GDPR and cookies, forms, analytics. Solving that once, properly, and reusing it is exactly what industrialising means.

The second is that the ecosystem is fragile. A WordPress site is core + theme + third party plugins, each on its own release schedule. Without a process that pins versions, tests updates and lets you roll back, every update is a gamble.

The third is the team. Agencies mix developers, designers, project managers and freelancers, and people move on. Standards have to live in the system, not in the heads of the same two seniors (who also go on holiday 😜).

And then there's the money. Recurring maintenance is an agency's most stable business, and it's the one that gains the most from automation. With controlled updates, verified backups, monitoring and visual regression, one person can look after many more sites without lowering the bar.

## The six layers

I'd organise it in six layers. You can adopt them one at a time, but the value shows up when they're connected.

| Layer | What it solves | Usual tools |
|---|---|---|
| 1. Base platform | One starting point for every project: repository layout, dependencies through Composer, per-environment config | Roots Bedrock, Composer, WP-CLI |
| 2. Component library | Blocks, patterns and an in-house functionality plugin reused across clients | Gutenberg, theme.json, block patterns, internal utilities plugin |
| 3. Reproducible environments | Local, staging and production behave the same, and anyone can spin up the project in minutes | Docker, DDEV, wp-env, per-branch preview environments |
| 4. Quality and deploy pipeline | Nothing reaches production without passing the same checks | GitHub Actions or GitLab CI, PHPCS with WordPress Coding Standards, PHPStan, PHPUnit, Playwright, Lighthouse CI |
| 5. Operations and maintenance | Controlled updates, verified backups, monitoring and alerts | Renovate or Dependabot, WP-CLI, UptimeRobot or similar, visual regression |
| 6. Governance and metrics | Approved plugin catalogue, standards, recorded decisions and process metrics | ADRs, delivery metrics dashboard |

Two rules run through every layer.

The first is that code and content travel separately. Code lives in Git and ships through the pipeline. Content and dynamic configuration live in the database and get synced explicitly. That boundary is what prevents the classic "someone edited production by hand".

The second is that anything that repeats becomes a versioned asset. If two projects need the same testimonials block, the same GDPR consent form or the same cache setup, you stop copying it and it becomes a component with its own version and changelog.

## How I'd set it up in an agency

Take an agency that builds corporate sites and WooCommerce shops and wants to stop hand-building every project. I'd start with three in-house repositories and a project convention.

The three repositories:

- factory-starter: the project template, based on Bedrock. It comes with Composer, per-environment config, the local environment on DDEV and the folder structure already decided.
- factory-components: a private Composer package with the block-based parent theme, patterns, custom blocks and an mu-plugin with what every site needs: security hardening, headers, performance tweaks and GDPR utilities.
- factory-pipelines: reusable CI/CD workflows that each project calls instead of copying.

A client project ends up like this:

```text
client-acme/
  composer.json            # core, plugins and components, pinned versions
  composer.lock
  config/
    application.php
    environments/          # development, staging, production
  web/
    app/
      mu-plugins/          # factory-components and client logic
      plugins/             # only from the approved catalogue
      themes/
        acme/              # child theme: theme.json with the client's brand
  tests/
    e2e/                   # critical flows with Playwright
    visual/                # reference screenshots
  .ddev/                   # reproducible local environment
  .github/workflows/       # calls factory-pipelines
```

What's specific to the client stays in the child theme, its own blocks or integrations, and the content. Everything else is inherited and versioned.

The shared pipeline is called like this:

```yaml
name: quality-and-deploy
on:
  pull_request:
  push:
    branches: [main]
jobs:
  pipeline:
    uses: agency/factory-pipelines/.github/workflows/wordpress.yml@v2
    with:
      php-version: "8.2"
      visual-regression: true
    secrets: inherit
```

That workflow runs, in order: Composer validation, PHPCS for style and PHPStan for static analysis, unit tests, end-to-end tests and visual regression against an ephemeral environment, and a performance and accessibility audit. If everything passes, it publishes to staging. Production needs manual approval.

Plugins are installed through Composer from WPackagist (or a private repository for paid ones), always with a pinned version. Renovate opens a pull request whenever a new version comes out and the pipeline tests it before anyone looks at it. Updating a plugin stops being an act of faith and becomes a branch with test results.

## One project, start to finish

It's easiest to understand by following a project from brief to maintenance.

1. Brief. Instead of a blank page, sales and tech tick which catalogue modules the client needs: blog, shop, multilingual, members area, advanced forms. That feeds the estimate and removes surprises.
2. Project setup. A scaffolding command creates the repo from factory-starter, sets up the environments and has the skeleton on staging the same day.
3. Design. It gets translated into theme.json: colours, typography and spacing as tokens. The child theme inherits the rest from the parent.
4. Development. Each pull request spins up a preview URL where the client or the project manager reviews the change without asking anyone for access.
5. Quality. Style, static analysis, tests, visual regression, performance and accessibility are checked on every change. Failures reach the developer in minutes, not the client in weeks.
6. Deploy. Staging updates itself. Production needs approval, ships through the same mechanism and can roll back to the previous version.
7. Operations. Monitoring, verified backups and automatic update pull requests. Monthly maintenance goes from manual work to reviewing results.
8. Back to the catalogue. If something built for this client is useful to others, it goes back into factory-components with its documentation. This step is what makes the factory get better with every project instead of just piling them up.

## AI agents inside the factory

I work with agents every day, at Katara and with Hermes Agent on our own project, and I have a pretty clear opinion: they fit much better in a factory than in a handcrafted project. A factory already has explicit conventions, tests and quality gates, which is exactly what an agent needs to work safely. Without that, an agent produces code that looks right and that nobody knows how to validate.

My rule is that agents work inside the pipeline, never above it. They open pull requests, they don't deploy, and their changes go through the same checks as anyone else's.

Some people go much further. [StrongDM's software factory](https://factory.strongdm.ai/) has as a principle that code is neither written nor reviewed by humans. It's an interesting experiment, but in an agency that answers to its clients I'd keep a person approving everything that goes to production.

| Task | What an agent can do | What stays human |
|---|---|---|
| Block and pattern scaffolding | Generate the skeleton following the repository convention | Decide which component deserves to exist |
| Tests | Propose test cases and regressions for new blocks | Define which flows are business critical |
| Updates | Read a plugin's changelog, summarise the risk and prepare the pull request | Approve the release to production |
| Content and accessibility | Suggest alt text, review headings, find broken links | Check tone, brand and accuracy |
| Code review | First pass against the agency's standards | Final architecture and security review |
| Migrations | Prepare scripts and mappings between content structures | Verify the data and decide the cutover |

For this to work, agents need persistent context: an instructions file in factory-starter with the project conventions, the approved plugin catalogue and the recorded technical decisions. The better documented the factory is, the better the agents work, and the agents themselves help keep that documentation up to date.

You also have to treat them like any other actor with access: least privilege, separate credentials per environment, a log of what they did and, if the agency handles client data, control over what information they can see and send to an external model. Skip that part and the client's legal team will put the brakes on, and they'll be right.

## Quality, security and governance

A factory without governance ends up as a pile of scripts nobody dares to touch. This is what keeps it healthy.

An approved plugin catalogue. Each plugin is evaluated once: active maintenance, security history, performance impact, licence and alternatives. If a project needs something that isn't there, it asks, and if it's approved it goes in for everyone.

Secure by default. All the hardening (headers, disabling file editing from the dashboard, REST API limits, password policy, 2FA for admins) lives in the factory's mu-plugin, so it doesn't depend on someone remembering to turn it on.

Secrets don't go in the repository. They're injected per environment from the CI provider's or the infrastructure's secret manager.

Technical decisions get written down. Why this cache plugin, why this multilingual approach: every relevant decision is stored as a short ADR in the repo. Rotating teams appreciate it, and so do the agents.

The process gets measured. I'd use an adaptation of the [DORA metrics](https://dora.dev/guides/dora-metrics/): time from brief to first staging deploy, deploy frequency, percentage of changes that cause incidents and mean time to recovery. If they don't improve, something on the assembly line isn't working.

And the factory itself has versions. Shared components and pipelines use semantic versioning, and each project upgrades when it suits it, with a changelog that explains what changes. Touching the factory without versioning it can break dozens of sites at once.

## How to start without stopping the agency

You don't need the whole thing before you start using it. I'd go in phases, each useful on its own, and not move to the next until the previous one is in real use.

1. A common base. Create factory-starter with Bedrock, Composer and a reproducible local environment, and use it on the next new project even if it's small. Done when you've shipped a project from the template.
2. Automated quality. Add the pipeline with PHPCS, static analysis and deploys to staging. Done when nobody deploys to staging by hand.
3. Reusable components. Pull into the shared package whatever you've already copied between two or more projects: the parent theme, the most repeated blocks, the hardening mu-plugin. Done when a new project reuses components without copying them.
4. Operations. Automate updates, verified backups, monitoring and visual regression, starting with your recurring maintenance clients. Done when monthly updates arrive as pull requests with tests.
5. Agents and metrics. With a stable base, bring agents into the pipeline and start measuring. Done when the team reviews the metrics regularly.

And a few mistakes worth avoiding:

- migrating every old site at once. Start with new ones and the most profitable maintenance contracts.
- wanting a perfect factory before using it. It gets refined on real projects, not in the abstract.
- standardising so much that designs lose their personality. The factory automates what's common and leaves alone what the client pays to make different.
- leaving it without an owner. Someone on the team has to treat it as an internal product, with a roadmap, versions and time allocated.
- forgetting the non-technical team. If designers and project managers don't understand the flow, they'll work around it.

## To wrap up

A software factory takes the agency's experience out of a few people's heads and turns it into a system that runs on its own. Each new project costs less, and recurring maintenance becomes more profitable and less risky.

It's not all or nothing either. You can start this week with a project template and a minimal pipeline, and let it grow with every delivery.

At Distributed Labs we work on distributed systems, automation and AI agents. If you run an agency and want to see what the factory would look like in your case, write to us and let's talk.
