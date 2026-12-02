<p align="center">
  <img src="./banner.svg" alt="WAVEX: Open Networking. Private by Design." width="100%">
</p>

<p align="center">
  <a href="https://waveinno.com"><img alt="by WAVEINNO" src="https://img.shields.io/badge/by-WAVEINNO-22B8FF?style=flat-square&labelColor=0B1530"></a>
  <img alt="Licence: Apache-2.0" src="https://img.shields.io/badge/licence-Apache--2.0-2F6BFF?style=flat-square&labelColor=0B1530">
  <img alt="Post-quantum: ML-KEM-768" src="https://img.shields.io/badge/post--quantum-ML--KEM--768-22B8FF?style=flat-square&labelColor=0B1530">
  <img alt="Status: pre-1.0" src="https://img.shields.io/badge/status-pre--1.0-5D7296?style=flat-square&labelColor=0B1530">
</p>

<h3 align="center">An open-source VPN protocol, post-quantum from the first packet,<br>with a gateway anyone can run.</h3>

<br>

**WAVEX** takes the design that made WireGuard the reference for modern VPNs (one round trip, a fixed set of
proven primitives, nothing to negotiate) and adds what it leaves out: a key exchange that stays private even
against a future quantum computer, and a server you can install on your own machine with one command.

|  |  |
|---|---|
| 🔐 **Post-quantum** | Noise IK with X25519, hybrid with ML-KEM-768 (FIPS 203). Every session key needs both broken. |
| ⚡ **One round trip** | Connect in a single exchange; 32 bytes of overhead per packet; roams between Wi-Fi and mobile data. |
| 🛰️ **Quiet** | A gateway answers nothing but an authenticated handshake. Scanners see a closed port. |
| 📈 **Built to scale** | 2,000 devices on one server at about 8% CPU in our tests, with DoS cookies under load. |
| 🏠 **Yours to run** | One command turns any Linux server into a WAVEX gateway. No account, no vendor. |

## The WAVEX family

| | |
|---|---|
| **[WAVEX Protocol](https://github.com/wavexVPN/wavex#readme)** | The open specification: handshake, packets, timers. |
| **[WAVEX Core](https://github.com/wavexVPN/wavex/tree/main/core)** | The protocol engine. |
| **[WAVEX Gateway](https://github.com/wavexVPN/wavex#run-your-own-server)** | The server, for your VPS, dedicated server, data centre or cloud. |
| **[WAVEX CLI](https://github.com/wavexVPN/wavex/tree/main/cli)** | The `wavex` command for Linux servers, routers and testing. |
| **[WAVEX Connect](https://github.com/wavexVPN/wavex-connect)** | The WAVEX app. **Windows preview: [download](https://github.com/wavexVPN/wavex-connect/releases/latest)**; macOS, Linux, Android and iOS *(planned)*. |
| **[WAVEX SDK](https://github.com/wavexVPN/wavex-sdk)** | WAVEX inside your own apps: a C library for any language. **Windows preview: [download](https://github.com/wavexVPN/wavex-sdk/releases/latest)**; mobile *(planned)*. |
| **WAVEX Network** | Gateways run by WAVEINNO and other providers, so no one depends on one *(planned)*. |

## Beyond VPN

WAVEX is built to grow into private networking as a whole: enterprise access with zero-trust policy,
site-to-site links and mesh networks, a self-hosted control plane, and a federated network of gateways run by many
providers.

## Trust, in the open

WAVEX is pre-1.0 and **not yet independently audited**. Before it is called production-ready it will have a
specification complete enough for independent implementations, a formal model of its handshake, an independent
cryptographic audit, and signed, reproducible releases. We will publish each as it happens, in the
[roadmap](https://github.com/wavexVPN/wavex/blob/main/ROADMAP.md).

## Get involved

Read [how WAVEX works](https://github.com/wavexVPN/wavex#readme), see [where it is going](https://github.com/wavexVPN/wavex/blob/main/ROADMAP.md),
and [contribute](https://github.com/wavexVPN/wavex/blob/main/CONTRIBUTING.md). Found a security problem? Report it
privately: [SECURITY.md](https://github.com/wavexVPN/wavex/blob/main/SECURITY.md).

<br>

<p align="center">
  <sub>Built by <a href="https://waveinno.com"><b>WAVEINNO</b></a> · Open Networking. Private by Design.</sub>
</p>
