# Global Raffle+

**Historical Python workflow-automation experiment.**

A personal project exploring how independent command-line tools, HTTP requests, browser automation, email processing, local data files and Android automation can be combined into a multi-stage workflow.

> Historical project · Not a supported service · Not affiliated with Global Citizen

## Origin

I built the original project because I wanted to attend a concert featuring The Weeknd. It was a short-lived personal experiment, and I prioritized making the workflow work over building a maintainable, production-ready application. I ultimately obtained tickets, but the artist withdrew from the event.

The repository documents that earlier work. It is not presented as an example of acceptable production automation.

## Technical scope

The original implementation contains independent Python scripts using several different interfaces and execution environments:

| Area | Technologies |
| --- | --- |
| Data handling | CSV, SQLite and local files |
| HTTP communication | requests and structured responses |
| Email processing | IMAP, MIME and HTML parsing |
| Browser automation | Selenium and Camoufox |
| Mobile automation | Appium and Android tooling |
| Configuration | Local files and environment variables |

The scripts use filesystem artifacts to hand information between stages rather than a shared orchestration runtime. That kept the initial implementation simple, but also created coupling, fragile handoffs and difficult recovery behavior.

See [engineering retrospective](docs/engineering-notes.md) for lessons from that design.

## Important limitations

The historical project targeted the Global Citizen rewards and raffle platform and included bulk account registration, engagement automation and session capture. Those activities can violate service terms and undermine fair access. This repository is not a guide to running them, and the historical implementation should not be deployed against a live third-party service.

The original files include data artifacts and local configuration examples that have not been verified as safe to publish. There is no current runtime verification, locked dependency set, test suite or supported installation path.

A future educational successor would need a mock service, synthetic fixtures and authorized testing boundaries. It would be a separate project rather than a claim that the historical implementation already meets those standards.

## Author

[Habib](https://github.com/hxbib)

This is an independent historical project, not affiliated with or endorsed by Global Citizen.
