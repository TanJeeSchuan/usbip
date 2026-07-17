# Codex Micro `usbip` fork

This branch is based on [`jiegec/usbip`](https://github.com/jiegec/usbip) and is
used by the `codex-micro-emulate` repository as its top-level `usbip/`
submodule.

- Upstream base: `dbc8ffdb9c08211b175e0192b0f3ae3f5257b833`
- Upstream version: `0.8.0`
- License: MIT; see [`LICENSE`](LICENSE)

## Local change

`src/device.rs` treats an absent string descriptor at reserved index `0xEE` as
a successful zero-length response. Windows probes this index while looking for
the legacy Microsoft OS descriptor during enumeration. With upstream behavior,
the missing index becomes `InvalidInput`, which the server serializes as a
generic failed `USBIP_RET_SUBMIT`; that prevented enumeration through the
verified usbip-win2 client.

The exception is deliberately limited to `0xEE`. Other unknown string indices
retain upstream's error behavior, and unit tests cover both cases.

## Standards note

Microsoft specifies that a device without a valid descriptor at `0xEE` should
STALL the control request. The zero-length success used here is therefore a
compatibility workaround, not the standards-correct protocol response. Upstream
currently exposes `io::Result<Vec<u8>>` from URB handlers and collapses all
errors into a generic failed submit, so it cannot express a control-pipe STALL.

The superproject records the supporting research and a draft upstream issue in:

- `hid-prototype/docs/research/usb-string-descriptor-0xee.md`
- `hid-prototype/docs/upstream/usbip-control-transfer-stall-issue.md`

## Removal criteria

Remove the local change when upstream can represent a stalled control transfer
and serialize it with the appropriate USB/IP URB status, then update the
superproject's submodule pointer to that upstream revision.

## Updating this branch

1. Fetch the `upstream` remote and choose the desired upstream commit.
2. Rebase or recreate this narrow change only if it is still required.
3. Update the upstream base recorded above.
4. Run this crate's tests and the superproject's HID prototype test suite.
5. Recheck Windows enumeration with usbip-win2.
