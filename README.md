# VORTEX

![VORTEX logo](assets/brand/vortex-logo-dark-v1.png)

VORTEX is a network resilience testing project for security and infrastructure teams working in authorised labs. It helps teams understand how a service or network control responds to test traffic and compare results after a configuration change.

## What VORTEX does

- **Plan repeatable tests.** Use a web dashboard to define and review a test configuration, then export it for reuse.
- **Run bounded tests in an isolated lab.** Follow progress during a test and review the recorded outcome afterwards.
- **Compare sending with delivery.** A separate receiver is designed to measure which test packets arrived. Comparing its observations with the sender's counters helps teams spot differences between what was submitted and what reached the destination.

For example, a team testing a change to a network control can compare two runs with the same test configuration and review how the observed delivery changed.

## Dashboard walkthrough

The first four screenshots show VORTEX in browser simulation mode with fictional data and synthetic counters. The simulation sends no network traffic.

### Configure a test

The builder brings the target, traffic profile, rate and duration into one view. This example uses a fixture address in browser simulation mode.

![VORTEX test builder showing the demo target, traffic profile, rate and duration before review](assets/screenshots/test-builder.png)

### Review a test

Inspect the configuration and its limits before starting. Export the configuration to reuse it later.

![VORTEX configuration review with the simulation settings and limits](assets/screenshots/plan.png)

### Follow progress

See elapsed time, synthetic counters and the stop control in the run view.

![VORTEX simulation progress with counters and a stop button](assets/screenshots/progress.png)

### Inspect results

Reopen a run in the Results view, check how it ended and export the outcome alongside its configuration.

![VORTEX simulation results with a retained run selector and report export buttons](assets/screenshots/results.png)

### Compare sender and receiver evidence

In this demo report, the sender submitted 100 packets and the receiver matched 96 at its UDP socket. The report shows the two counters side by side, along with the retained observation window. The counters come from different measurement points, so the difference alone cannot establish packet loss. The screenshot uses synthetic data from a browser test.

![Demo VORTEX receiver report showing 100 packets submitted and 96 packets matched at the UDP socket](assets/screenshots/receiver-report.png)

## Development status

The dashboard, offline planning tools and isolated Linux lab are in development. Independent receiver reporting is being developed and tested. The project is currently scoped to isolated, authorised lab use.

This GitHub repository is the public project overview. Source code and developer documentation are maintained in a private Gitea repository. Public builds are currently unavailable.
