<img align="right" width="76" height="76" alt="" src="https://raw.githubusercontent.com/tasc-run/workspace/main/design-system/identity/find.svg">

# Tasc Find

An open, experimental protocol for finding lost devices over LoRa. A community relay can forward an encrypted report without reading its coordinates. Build and test a relay without Tasc OS, a Tasc device or an account.

[Try the relay](https://find.tasc.run/#relay) · [Documentation](docs/index.md) · [Packet format](docs/find-network.md) · [Roadmap](https://github.com/tasc-run/specs/blob/main/docs/roadmap.md) · [Discussions](https://github.com/orgs/tasc-run/discussions) · [Contributors](CONTRIBUTORS.md)

## Project status

**Early development — establishing the foundations.**

- **Available today.** The [reference relay](find/relay.ts) and [JSON vectors](find/vectors.json) let you test consent, packet shape, expiry, duplicate suppression and forwarding across two hops.
- **Experimental.** The [network simulator](https://sim.tasc.run/core/?app=finder) models five devices, two relays and an optional gateway. The [serial bench](https://github.com/tasc-run/core/tree/main/firmware/relay) exercises the Rust and TinyGo routing policies in QEMU.
- **Open work.** Radio framing, real pairing, safeguards against unwanted tracking and regional validation are pending. No physical repeater has been qualified. Meshtastic and MeshCore each require a separate adapter.

Use synthetic data. Tasc Find cannot contact emergency services.

## Development

With Git and Node.js 22.23.4 or newer, run the tests directly from a clean checkout.

```sh
git clone https://github.com/tasc-run/find.git
cd find
node --test
```

No package installation or sibling repository is required. Once cloned, the tests run offline. To check a relay in another language, follow the [vector replay instructions](find/README.md#replay-the-vectors) and compare the complete reply, including the forwarded bytes.

## Across Tasc

[Core](https://github.com/tasc-run/core/blob/main/docs/find-network.md) runs the device experiment. [Link](https://github.com/tasc-run/link/blob/main/docs/index.md#tasc-find) prepares and opens synthetic reports. [Gateway](https://github.com/tasc-run/gateway/blob/main/docs/index.md#tasc-find) holds them through a simulated outage. [Workspace](https://github.com/tasc-run/workspace/blob/main/docs/index.md#tasc-find-repeaters) coordinates the full integration tests.

[Contributing](https://github.com/tasc-run/.github/blob/main/CONTRIBUTING.md) · [Code of conduct](https://github.com/tasc-run/.github/blob/main/CODE_OF_CONDUCT.md) · [Security reporting](https://github.com/tasc-run/.github/blob/main/SECURITY.md) · [Governance](https://github.com/tasc-run/.github/blob/main/GOVERNANCE.md) · [RFCs](https://github.com/tasc-run/specs/tree/main/rfcs)

## License and provenance

The original code, executable tests and code examples use [Apache 2.0](LICENSE). The specification, documentation and JSON vectors use [CC BY 4.0](LICENSES/CC-BY-4.0.txt). The Tasc name and visual identity are reserved under the [brand policy](https://github.com/tasc-run/.github/blob/main/BRAND.md). Third-party works retain their own terms.

The relay, fixtures and guides originated in [Tasc Specs at 7d606c4](https://github.com/tasc-run/specs/tree/7d606c4fc5126da79a6803ae0ac5178ef9496bd6) by Tasc contributors. The guides have been adapted for this standalone repository, which now maintains the protocol, reference relay and test vectors.
