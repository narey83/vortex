# VORTEX

![VORTEX logo](assets/brand/vortex-logo-dark-v1.png)

![Status: active development](https://img.shields.io/badge/status-active%20development-orange)
![Rust engine](https://img.shields.io/badge/Rust-engine-000000?logo=rust&logoColor=white)
![.NET management API](https://img.shields.io/badge/.NET-management%20API-512BD4?logo=dotnet&logoColor=white)
![React dashboard](https://img.shields.io/badge/React-dashboard-149ECA?logo=react&logoColor=white)
[![Licence: Apache 2.0](https://img.shields.io/badge/licence-Apache%202.0-blue)](LICENSE)

VORTEX is a network resilience testing project for security and infrastructure teams working in authorised labs. It helps teams understand how a service or network control responds to test traffic and compare results after a configuration change.

## When to use VORTEX

Use VORTEX when you need a repeatable before-and-after test of a service or network change in an authorised lab. For example, an infrastructure team preparing a gateway update can record a baseline with a bounded test, repeat the same test after the update, and compare the traffic observed by the receiver. The saved configuration and run report give the team a record of what changed and what each run observed.

## What VORTEX does

- **Plan repeatable tests.** Use a web dashboard to define and review a test configuration, then export it for reuse.
- **Run bounded tests in an isolated lab.** Follow progress during a test and review the recorded outcome afterwards.
- **Compare sending with delivery.** A separate receiver is designed to measure which test packets arrived. Comparing its observations with the sender's counters helps teams spot differences between what was submitted and what reached the destination.

## Dashboard walkthrough

The walkthrough opens at the demo sign-in screen, shows how projects and environments organise work, then uses browser simulation to show the test workflow with fictional data and synthetic counters. The simulation sends no network traffic.

### Sign in

The sign-in screen is the entry point to the VORTEX workspace.

![VORTEX demo sign-in screen with the project logo and a Sign in button](assets/screenshots/sign-in.png)

### Organise tests by project and environment

Projects group related test plans. The example shows the **Demo storefront** project with **Staging** selected alongside **Development** and **Production**.

![VORTEX Projects view showing the Demo storefront project and its three environments](assets/screenshots/projects-and-environments.png)

### Reopen a saved test plan

Saved offline plans belong to the selected environment. In **Demo storefront / Staging**, use **Reopen** to review or reuse a plan. Saving edits creates a new copy and preserves the original.

![VORTEX saved test plans in the demo Staging environment, with Reopen buttons and two versions of the storefront API plan](assets/screenshots/saved-test-plans.png)

### Configure a test

The builder brings the target, traffic profile, rate and duration into one view. This example uses a fixture address in browser simulation mode.

![VORTEX test builder showing the demo target, traffic profile, rate and duration before review](assets/screenshots/test-builder.png)

### Expand advanced packet options

The demo shows settings for IP version, frame size, payload pattern, and packet and bandwidth limits. The available options depend on the selected traffic profile.

![Expanded VORTEX packet options in the browser simulation](assets/screenshots/advanced-packet-options.png)

### Check backend readiness

The backend selector shows whether an option is available for live runs or only for offline configuration. In this demo, AF_XDP is listed as **offline interface only**. The expanded panel shows that dependency metadata was found, kernel support has yet to be checked, and device qualification is pending.

![Demo VORTEX backend selector and expanded readiness panel showing AF_XDP as offline only](assets/screenshots/backend-readiness.png)

### See supported and planned test types

The isolated lab has presets for UDP, ICMP echo, DNS queries, TCP SYN, and HTTP GET. The demo's expanded **Other attack vectors and requirements** panel shows an unavailable test type and describes the related lab simulation being considered.

![Expanded VORTEX panel showing the unavailable test type and the proposed lab simulation](assets/screenshots/other-test-types.png)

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

In this demo report, the sender submitted 100 packets and the receiver matched 96 at its UDP socket. The report shows the two counters side by side, along with observation-window coverage. The counters come from different measurement points, so the difference alone cannot establish packet loss. The screenshot uses synthetic data from a browser test.

![Demo VORTEX receiver report showing 100 packets submitted and 96 packets matched at the UDP socket](assets/screenshots/receiver-report.png)

### Preview the exported PDF report

This PDF was exported from a separate demo run in browser simulation mode. It captures the test configuration, how the run ended, the sender counters and rate history in a shareable report.

![Exported VORTEX demo PDF showing the configuration, sender outcome and rate history](assets/screenshots/exported-pdf-report.png)

## Development status

🚧 **VORTEX is in active development.** The dashboard, offline planning tools and isolated Linux lab continue to evolve. Independent receiver reporting is being developed and tested. The project is currently scoped to isolated, authorised lab use.

**Planned PCAP support** includes importing a packet capture, editing a copy for an authorised lab and replaying it under bounded test limits. PCAP import, editing and replay are currently unavailable.

This GitHub repository is the public project overview. Source code and developer documentation are maintained in a private Gitea repository. Public builds are currently unavailable.
