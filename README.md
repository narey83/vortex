# VORTEX

![VORTEX logo](assets/brand/vortex-logo-dark-v1.png)

VORTEX is a network resilience testing project for security and infrastructure teams working in authorised labs. It helps teams understand how a service or network control responds to test traffic and compare results after a configuration change.

## What VORTEX does

- **Plan repeatable tests.** Use a web dashboard to define and review a test configuration, then export it for reuse.
- **Run bounded tests in an isolated lab.** Follow progress during a test and review the recorded outcome afterwards.
- **Compare sending with delivery.** A separate receiver is designed to measure which test packets arrived. Comparing its observations with the sender's counters helps teams spot differences between what was submitted and what reached the destination.

For example, a team testing a change to a network control can compare two runs with the same test configuration and review how the observed delivery changed.

## Development status

The dashboard, offline planning tools and isolated Linux lab are in development. Independent receiver reporting is being developed and tested. The project is currently scoped to isolated, authorised lab use.

This GitHub repository is the public project overview. Source code and developer documentation are maintained in a private Gitea repository. Public builds are currently unavailable.
