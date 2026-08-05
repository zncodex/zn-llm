# Security Policy

## Supported versions

| Version | Status |
|---|---|
| 1.0.0 | Supported |
| Earlier builds | Not supported |

Security fixes are issued for the latest release only. If you are running an older
build, update before reporting.

## Reporting a vulnerability

Report privately by email to **zncodex@gmail.com**. Please do not open a public issue,
a discussion or a pull request for a security problem.

A useful report includes:

- the ZN-LLM version, from the application's Settings screen;
- the SHA-256 of the `zn-llm.exe` you are running;
- your Windows version and GPU;
- what an attacker gains, and the smallest set of steps that demonstrates it.

You will get an acknowledgement as soon as the report is read. Please allow time for a
fix to be built and released before disclosing publicly.

## Scope

In scope: the ZN-LLM application and its local HTTP API, including authentication on the
API, handling of local API keys, the data directory, and the model and runtime download
paths.

Out of scope: the behaviour or output of any language model you choose to run, third-party
runtimes and libraries shipped with the release (report those upstream, and tell us so the
pinned version can be moved), and anything that requires an attacker to already have
administrative access to the machine.

## A note on the local API

The API binds to `127.0.0.1` and, on loopback, an API key is optional by design. Exposing
that port to a network, a container bridge or a tunnel is an explicit decision, and it makes
the model reachable by anything that can route to it. Use an API key and a firewall rule if
you choose to do that.
