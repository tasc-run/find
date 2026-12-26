# Tasc Find documentation

Choose the part you want to test. The browser and command-line examples work without physical radios. The test data is synthetic.

## Try a single relay

[Open the browser test](https://find.tasc.run/#relay). With R1 off, send the sample and observe the refusal. Enable R1, send the packet again and inspect the response. The hop count rises by one and the packet bytes stay unchanged. Replay the packet to see duplicate suppression. Reset the relay to clear its memory and turn forwarding off.

## Implement the protocol

1. Read the [packet layout and trust boundaries](find-network.md). The relay handles an opaque envelope. A witness reports its own position, which may differ from the lost device’s position.
2. Run `node --test` from the repository root. See the [standalone kit](../find/README.md) for a minimal TypeScript example and instructions for other languages.
3. Feed the [JSON vectors](../find/vectors.json) to your implementation. Compare every response with the expected line. The serial commands describe the bench interface. Radio framing is still open.

## Plan a repeater

The [international guide](find-relay.md) covers the roles of the source, repeater, receiver and optional gateway. It also explains how to measure a solar node’s energy demand. Choose the installation country before selecting a board and antenna.

[Europe](find-relay/europe.md) · [Americas](find-relay/americas.md) · [Asia and Oceania](find-relay/asia-pacific.md) · [Guida in italiano](find-relay.it.md)

## Test an entire route

Use the [virtual network](https://sim.tasc.run/core/?app=finder) to compare a device fix with a witness report. Disconnect the gateway, wait five simulated minutes and reconnect. Try the same exercise with a fifteen-minute delay to check expiry.

To run the [separate firmware checks](https://github.com/tasc-run/workspace/blob/main/docs/index.md#tasc-find-repeaters), use the local Workspace environment. The [Core serial bench](https://github.com/tasc-run/core/tree/main/firmware/relay#uart-exercise) tests encrypted packet forwarding in QEMU. Keep emulator builds off physical boards.

## Contribute

Propose a change through a [public RFC](https://github.com/tasc-run/specs/tree/main/rfcs). Report a reproducible mismatch in [Find issues](https://github.com/tasc-run/find/issues) using the case name, expected and actual responses, software version and synthetic inputs. Keep locations and identifying logs private. Follow the [security policy](https://github.com/tasc-run/.github/blob/main/SECURITY.md) for potential vulnerabilities.
