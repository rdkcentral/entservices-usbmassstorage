# Proposal

## Why

The USBMassStorage Thunder plugin has no OpenSpec coverage. Its externally visible contract (JSON-RPC methods, notifications, lifecycle and error behavior) exists only in generated API docs and code, and the two disagree in places. A baseline spec grounded in actual plugin behavior makes the contract testable and reviewable.

## What Changes

- Add a single capability spec describing the USBMassStorage plugin contract: `getDeviceList`, `getMountPoints`, `getPartitionInfo`, the `onDeviceMounted` / `onDeviceUnmounted` notifications, lifecycle and configuration, error codes, USBDevice dependency handling, and mount security/filesystem behavior.
- Where `USBMassStorage.md` and the code differ, the spec follows the code.
- No source code changes.

## Capabilities

### New Capabilities
- `usb-mass-storage`: Mounting USB mass storage devices reported by the USBDevice plugin and exposing device, mount point, and partition information over JSON-RPC with mount/unmount notifications.

### Modified Capabilities

## Impact

- New file `openspec/specs/usb-mass-storage/spec.md` after sync/archive.
- No change to `plugin/`, build files, or tests.
- Documents dependency on the `org.rdk.UsbDevice` plugin and the `IUSBMassStorage` interface from entservices-apis.
