# RFC 119: Triage pipeline

- RFC: 119
- Author: Thibaud Colas
- Created: 2026-12-02
- Last Modified: 2026-12-02

## Abstract

Incremental automation of Wagtail’s triage process for issues and pull requests, to preserve our valuable contributors’ time from being wasted working with contributors who don’t meaningfully engage with the project.

## Rationale

Our most precious resource as open source contributors is our time to support the community around our projects. This time is currently at risk from an influx of contributors whose engagement is very superficial. They generate contributions where the triage and review burden isn’t commensurate with the long-term value for the project: questionable quality, lack of motivation to do more than AI prompting. There is a lot of busy work at the seams of the project. Given limited headroom – we need to focus our contributors’ time on load-bearing tasks.

We need to do this in a way that keeps encouraging meaningful engagement from new contributors, and that generally leads to more inclusive participation to the project. Where possible, we should prioritise triaging _contributions_, not _contributors_.

## Triage principles

Here are high-level principles to guide our new triage process:

- We prioritise contributions which:
  - Align with our [product strategy](https://wagtail.org/product-strategy/) and community ethos
  - Follow open source etiquette.
  - Come from people who clearly state and [understand their motivation](https://docs.wagtail.org/en/stable/contributing/first_contribution_guide.html#understand-your-motivations).
- We provide clear instructions and guidance:
  - Clear status indicators and recommended next steps at all stages.
  - Guidance that is actionable and easy to follow, reducing the cognitive load on contributors.
  - Timely feedback and responses.
- We automate repetitive tasks:
  - Initial screening and categorization.
  - Provisioning and execution of automated QA.
  - Prioritization and backlog management.

## Proposed pipeline
