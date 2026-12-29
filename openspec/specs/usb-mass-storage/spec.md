# USB Mass Storage Specification

## Purpose

Defines the externally visible behavior of the USBMassStorage Thunder plugin: mounting USB mass storage devices reported by the USBDevice plugin, exposing device, mount point and partition information over JSON-RPC, and notifying clients when devices are mounted or unmounted.

## Overview

Scope: three JSON-RPC methods (`getDeviceList`, `getMountPoints`, `getPartitionInfo`), two notifications (`onDeviceMounted`, `onDeviceUnmounted`), automatic mounting and unmounting driven by the `org.rdk.UsbDevice` plugin, and the plugin lifecycle and configuration. Filesystem mounting is limited to VFAT and EXFAT.

## Description

The USBMassStorage plugin is a Thunder (WPEFramework) plugin whose implementation runs out of process and implements `IUSBMassStorage`. It depends on the `org.rdk.UsbDevice` plugin for the list of connected devices and for plug-in/plug-out events, and mounts mass storage devices it is told about. Where `USBMassStorage.md` and the plugin code disagree, this spec follows the code.

## Requirements

### Requirement: Plugin identity and activation
The plugin SHALL be exposed as callsign `org.rdk.UsbMassStorage`, version 1.0.0, implementing `IUSBMassStorage`. It SHALL NOT start automatically by default, SHALL have startup order 45 and SHALL require the `Platform` precondition.

#### Scenario: Default configuration
- **WHEN** the plugin is installed with default build options
- **THEN** autostart is false, startup order is 45 and the `Platform` precondition applies

#### Scenario: Configurable autostart and startup order
- **WHEN** the build sets `PLUGIN_USB_MASS_STORAGE_AUTOSTART` or `PLUGIN_USB_MASS_STORAGE_STARTUPORDER`
- **THEN** the generated plugin configuration uses those values

### Requirement: Out-of-process implementation
The plugin SHALL run its implementation as a root object in the process mode given by `PLUGIN_USB_MASS_STORAGE_MODE`, loaded from the `USBMassStorageImplementation` library.

#### Scenario: Implementation available
- **WHEN** the plugin is activated and the implementation is created
- **THEN** the JSON-RPC methods and notifications are registered and activation returns an empty message

#### Scenario: Implementation cannot be created
- **WHEN** the plugin is activated and the implementation cannot be instantiated
- **THEN** activation fails with the message "USBMassStorage plugin could not be initialised"

### Requirement: Implementation configuration
During activation the plugin SHALL configure the implementation with its shell. The implementation SHALL look up the `org.rdk.UsbDevice` plugin, subscribe to its plug-in and plug-out notifications and mount any mass storage devices already present.

#### Scenario: Configuration fails
- **WHEN** the implementation's configuration call returns an error
- **THEN** activation fails with the message "UsbMassStorage could not be configured"

#### Scenario: Implementation lacks configuration interface
- **WHEN** the implementation does not provide the configuration interface
- **THEN** activation fails with the message "UsbMassStorage implementation did not provide a configuration interface"

#### Scenario: USBDevice plugin unavailable
- **WHEN** `org.rdk.UsbDevice` cannot be resolved during configuration
- **THEN** configuration still succeeds, no hot-plug events are received and no boot-time mounting occurs

### Requirement: Process failure handling
When the implementation's remote connection is lost, the plugin SHALL be deactivated with a failure reason.

#### Scenario: Implementation process terminates
- **WHEN** the out-of-process implementation connection is deactivated
- **THEN** the plugin is scheduled for deactivation with reason FAILURE

### Requirement: Clean deactivation
On deactivation the plugin SHALL unregister its JSON-RPC methods and notification sinks, release the implementation and terminate its remote connection if one exists.

#### Scenario: Normal deactivation
- **WHEN** the plugin is deactivated
- **THEN** methods and notifications are unregistered and the implementation process is terminated

### Requirement: Boot-time mounting
On configuration the implementation SHALL mount every device reported by `org.rdk.UsbDevice` with USB class mass storage and a non-empty device path. It SHALL skip devices of other classes and devices with an empty path.

#### Scenario: Mass storage device present at start
- **WHEN** configuration completes and a mass storage device is already connected
- **THEN** the device is mounted and listed by `getDeviceList`

#### Scenario: Non-storage device present at start
- **WHEN** a device of a non-mass-storage class is connected
- **THEN** it is ignored and not listed

### Requirement: Hot-plug mounting
When `org.rdk.UsbDevice` reports a mass storage device plugged in, the implementation SHALL mount it and notify subscribers. Devices of other classes SHALL be ignored.

#### Scenario: Mass storage device plugged in
- **WHEN** a mass storage device with a non-empty path is plugged in
- **THEN** its partitions are mounted and `onDeviceMounted` is sent

#### Scenario: Non-storage device plugged in
- **WHEN** a non-mass-storage device is plugged in
- **THEN** nothing is mounted and no notification is sent

### Requirement: Hot-plug unmounting
When `org.rdk.UsbDevice` reports a mass storage device plugged out, the implementation SHALL unmount its partitions, remove their mount directories, forget the device and notify subscribers.

#### Scenario: Mounted device removed
- **WHEN** a mounted mass storage device is plugged out and at least one partition unmounts successfully
- **THEN** `onDeviceUnmounted` is sent with the device and its mount points, and `getDeviceList` no longer lists it

#### Scenario: All unmounts fail
- **WHEN** every unmount attempt for the removed device fails
- **THEN** no `onDeviceUnmounted` notification is sent

#### Scenario: Device never mounted
- **WHEN** a plugged-out device has no recorded mount points
- **THEN** it is removed from the device list and no notification is sent

### Requirement: Partition discovery and mount points
The implementation SHALL mount each partition of a device on its own mount point. For a device with a single partition, the device itself SHALL be mounted. Mount points SHALL be created as `/tmp/media/usbN` using the lowest unused N starting at 1.

#### Scenario: Multiple partitions
- **WHEN** a device has partitions sda1 and sda2
- **THEN** each is mounted on a separate `/tmp/media/usbN` path and the whole-disk node is not mounted

#### Scenario: Mount point numbering
- **WHEN** `/tmp/media/usb1` already exists
- **THEN** the next mount uses `/tmp/media/usb2`

### Requirement: Supported filesystems
The implementation SHALL attempt to mount each partition as VFAT first and EXFAT second. A partition that mounts with neither SHALL be skipped and its mount directory removed.

#### Scenario: VFAT partition
- **WHEN** a partition mounts as VFAT
- **THEN** its mount info reports file system VFAT

#### Scenario: EXFAT partition
- **WHEN** VFAT mounting fails and EXFAT mounting succeeds
- **THEN** its mount info reports file system EXFAT

#### Scenario: Unsupported filesystem
- **WHEN** neither VFAT nor EXFAT mounting succeeds
- **THEN** the partition is not reported and its directory is removed

### Requirement: Mount security restrictions
Every USB filesystem SHALL be mounted with the no-setuid (`MS_NOSUID`), no-device-nodes (`MS_NODEV`) and no-exec (`MS_NOEXEC`) flags. Mount info SHALL report mount flags as `READ_WRITE`.

#### Scenario: Mount flags applied
- **WHEN** any partition is mounted
- **THEN** the mount call includes `MS_NOSUID`, `MS_NODEV` and `MS_NOEXEC`

### Requirement: Mount failure reporting
If no partition of a device can be mounted, the implementation SHALL NOT add the device to the device list through the hot-plug path and SHALL NOT send `onDeviceMounted`.

#### Scenario: Nothing mountable
- **WHEN** a plugged-in storage device has no mountable partition
- **THEN** no `onDeviceMounted` notification is sent

### Requirement: getDeviceList method
`getDeviceList` SHALL return `deviceInfo`, an array of objects with `deviceName` and `devicePath` for each known mass storage device. It SHALL query `org.rdk.UsbDevice` for mass storage devices when none are currently known.

#### Scenario: Devices known
- **WHEN** `getDeviceList` is called and devices are mounted
- **THEN** the result lists each device's name and path with success status

#### Scenario: Device list from USBDevice plugin
- **WHEN** no devices are known and `org.rdk.UsbDevice` reports a mass storage device
- **THEN** the result includes that device

#### Scenario: No devices available
- **WHEN** no device is known and `org.rdk.UsbDevice` reports none or fails
- **THEN** the call returns a general error

### Requirement: getMountPoints method
`getMountPoints` SHALL take `deviceName` and return `mountPoints`, an array of objects with `partitionName`, `mountFlags`, `mountPath` and `fileSystem` for that device.

#### Scenario: Mounted device
- **WHEN** `getMountPoints` is called with the name of a mounted device
- **THEN** the result lists every mount point of that device

#### Scenario: Empty device name
- **WHEN** `getMountPoints` is called with an empty `deviceName`
- **THEN** the call fails with an invalid parameter error

#### Scenario: Unknown device name
- **WHEN** `deviceName` matches no known device
- **THEN** the call fails with `ERROR_INVALID_DEVICENAME`

### Requirement: getPartitionInfo method
`getPartitionInfo` SHALL take `mountPath` and return `partitionInfo` with `fileSystem`, `size`, `startSector`, `numSectors`, `sectorSize`, `totalSpace`, `usedSpace` and `availableSpace`. `size`, `totalSpace`, `usedSpace` and `availableSpace` SHALL be in MB and `sectorSize` in bytes.

#### Scenario: Valid mount path
- **WHEN** `getPartitionInfo` is called with the mount path of a mounted partition
- **THEN** the result contains all partition fields and `usedSpace` equals `totalSpace` minus `availableSpace`

#### Scenario: Empty mount path
- **WHEN** `mountPath` is empty
- **THEN** the call fails with an invalid parameter error

#### Scenario: Unknown mount path
- **WHEN** `mountPath` matches no recorded mount point
- **THEN** the call fails with `ERROR_INVALID_MOUNTPOINT`

#### Scenario: Partition statistics unavailable
- **WHEN** the filesystem statistics, device open, or size queries fail
- **THEN** the call fails with a general error

### Requirement: onDeviceMounted notification
After a successful mount, the plugin SHALL broadcast `onDeviceMounted` to all registered JSON-RPC clients with the device (`deviceName`, `devicePath`) under `deviceinfo` and its `mountPoints` array.

#### Scenario: Device mounted
- **WHEN** a plugged-in device is mounted
- **THEN** each subscribed client receives `onDeviceMounted` with `deviceinfo` and `mountPoints`

### Requirement: onDeviceUnmounted notification
After a successful unmount, the plugin SHALL broadcast `onDeviceUnmounted` to all registered JSON-RPC clients with the device under `deviceinfo` and the `mountPoints` that were unmounted.

#### Scenario: Device unmounted
- **WHEN** a plugged-out device is unmounted
- **THEN** each subscribed client receives `onDeviceUnmounted` with `deviceinfo` and `mountPoints`

### Requirement: Notification subscription management
The implementation SHALL accept each notification sink once. Unregistering a sink that was never registered SHALL return a general error.

#### Scenario: Duplicate registration
- **WHEN** the same sink is registered twice
- **THEN** it receives each event once

#### Scenario: Unknown unregistration
- **WHEN** an unregistered sink is unregistered
- **THEN** a general error is returned

## Architecture / Design

```
  JSON-RPC client
     |  getDeviceList / getMountPoints / getPartitionInfo
     v  ^ onDeviceMounted / onDeviceUnmounted
+------------------------------------+
| USBMassStorage (front plugin)      |  plugin/USBMassStorage.h/.cpp
| IPlugin, JSON-RPC registration     |
+------------------+-----------------+
                   | COM-RPC, out of process (Root, 5000 ms timeout)
                   v
+------------------------------------+      +-----------------------------+
| USBMassStorageImplementation       |<---->| org.rdk.UsbDevice           |
| IUSBMassStorage, IConfiguration    |      | GetDeviceList,              |
| plugin/USBMassStorageImpl...h/.cpp |      | OnDevicePluggedIn/Out       |
+------------------+-----------------+      +-----------------------------+
                   | Job on Thunder worker pool
                   v
   mount / umount / statfs / statvfs / ioctl  ->  /tmp/media/usbN
```

| Component | Role | Code |
| :-- | :-- | :-- |
| `USBMassStorage` | Front plugin; activation, JSON-RPC registration, notification fan-out | `plugin/USBMassStorage.h`, `plugin/USBMassStorage.cpp` |
| `USBMassStorage::Notification` | Receives remote-connection and implementation events | `plugin/USBMassStorage.h`, `plugin/USBMassStorage.cpp` |
| `USBMassStorageImplementation` | Device list, mount info, mounting, partition info | `plugin/USBMassStorageImplementation.h`, `plugin/USBMassStorageImplementation.cpp` |
| `USBDeviceNotification` | Adapts `org.rdk.UsbDevice` plug-in and plug-out events | `plugin/USBMassStorageImplementation.h` |
| `Job` | Runs mount and unmount on the worker pool | `plugin/USBMassStorageImplementation.h` |
| Plugin configuration | Callsign, autostart, startup order, root mode, locator | `plugin/USBMassStorage.conf.in`, `plugin/USBMassStorage.config`, `plugin/CMakeLists.txt` |

- `USBMassStorage` loads `USBMassStorageImplementation` out of process through the Thunder root object.
- `USBMassStorageImplementation` subscribes to `org.rdk.UsbDevice` through `IUSBDevice::INotification` and dispatches mount and unmount work to the Thunder worker pool.
- Mount and unmount events are forwarded to the front plugin through `IUSBMassStorage::INotification`, then broadcast as JSON-RPC notifications.

## External Interfaces

- JSON-RPC methods: `getDeviceList`, `getMountPoints`, `getPartitionInfo` (see the method requirements above).
- JSON-RPC notifications: `onDeviceMounted`, `onDeviceUnmounted`.
- Required plugin: `org.rdk.UsbDevice` (`IUSBDevice`).
- Interface definition: `IUSBMassStorage` in entservices-apis.

### Data types

| Field | Type | Notes |
| :-- | :-- | :-- |
| `deviceName`, `devicePath`, `partitionName`, `mountPath` | string | |
| `mountFlags` | string enum | `READ_ONLY`, `READ_WRITE` |
| `fileSystem` | string enum | `UNKNOWN`, `MSDOS`, `VFAT`, `EXT4`, `EXFAT`; only `VFAT` and `EXFAT` are produced by mounting |
| `size`, `totalSpace`, `usedSpace`, `availableSpace` | integer | MB |
| `startSector`, `numSectors` | integer | sectors |
| `sectorSize` | integer | bytes |

### Method inputs and outputs

| Method | Input | Output | Errors |
| :-- | :-- | :-- | :-- |
| `getDeviceList` | none | `deviceInfo[]` of `deviceName`, `devicePath` | general error when no device is available |
| `getMountPoints` | `deviceName` | `mountPoints[]` of `partitionName`, `mountFlags`, `mountPath`, `fileSystem` | invalid parameter (empty name), `ERROR_INVALID_DEVICENAME` |
| `getPartitionInfo` | `mountPath` | `partitionInfo` of `fileSystem`, `size`, `startSector`, `numSectors`, `sectorSize`, `totalSpace`, `usedSpace`, `availableSpace` | invalid parameter (empty path), `ERROR_INVALID_MOUNTPOINT`, general error |

### Examples

```json
{ "jsonrpc": "2.0", "id": 1, "method": "org.rdk.UsbMassStorage.getMountPoints", "params": { "deviceName": "USB Flash Drive" } }
```

```json
{ "jsonrpc": "2.0", "id": 1, "result": { "mountPoints": [ { "partitionName": "/dev/sda1", "mountFlags": "READ_WRITE", "mountPath": "/tmp/media/usb1", "fileSystem": "VFAT" } ] } }
```

```json
{ "jsonrpc": "2.0", "id": 2, "method": "org.rdk.UsbMassStorage.getPartitionInfo", "params": { "mountPath": "/tmp/media/usb1" } }
```

```json
{ "jsonrpc": "2.0", "id": 2, "result": { "partitionInfo": { "fileSystem": "VFAT", "size": 1024, "startSector": 0, "numSectors": 2097152, "sectorSize": 512, "totalSpace": 1000, "usedSpace": 500, "availableSpace": 500 } } }
```

```json
{ "jsonrpc": "2.0", "method": "client.events.1.onDeviceMounted", "params": { "deviceinfo": { "deviceName": "USB Flash Drive", "devicePath": "/dev/sda" }, "mountPoints": [ { "partitionName": "/dev/sda1", "mountFlags": "READ_WRITE", "mountPath": "/tmp/media/usb1", "fileSystem": "VFAT" } ] } }
```

## Performance

- Activation waits at most 5000 ms for the implementation to be created; after that activation fails.
- Mount and unmount run asynchronously on the Thunder worker pool, so plug events do not block the USBDevice notification callback.
- `getPartitionInfo` is synchronous: it reads filesystem statistics and issues block-device queries on each call.
- No latency, throughput or resource targets are defined and no performance tests exist (see Open Queries).

## Security

### Threat model

| Threat | Mitigation | Residual risk |
| :-- | :-- | :-- |
| Untrusted USB media carries setuid binaries, executables or device nodes | Mounted with `MS_NOSUID`, `MS_NODEV`, `MS_NOEXEC` | Files can still be read and written because mounts are `READ_WRITE` |
| Malformed filesystem exploits a kernel driver | Only VFAT and EXFAT are attempted; no automatic filesystem probing | Kernel driver vulnerabilities |
| Client supplies a path to reach arbitrary files | `getPartitionInfo` accepts a `mountPath` only if it matches a recorded mount point; `getMountPoints` matches `deviceName` against known devices; mount directories are generated by the plugin under `/tmp/media` | None identified |
| Untrusted device path or name from the USBDevice plugin | Only devices of USB class mass storage with a non-empty path are handled | Partitions are found by substring match against `/proc/partitions`, so a similar device name could match extra entries |

### Security requirements

- Mount security restrictions are specified in "Mount security restrictions".

### Validation

- `USBMountSecurityTest` in `Tests/L1Tests/tests/test_USBMassStorage.cpp` checks each mount flag.

## Versioning & Compatibility

- Scheme: MAJOR.MINOR.PATCH, defined by `API_VERSION_NUMBER_MAJOR`, `API_VERSION_NUMBER_MINOR` and `API_VERSION_NUMBER_PATCH` in `plugin/USBMassStorage.cpp`. Current value is 1.0.0, registered with Thunder through `SERVICE_REGISTRATION` and the plugin `Metadata`.
- Compatibility surface: clients depend on the callsign, method names, parameters and results, notification names and payload keys, and the error codes listed in this spec.
- Dependencies: `IUSBMassStorage`, `IUSBDevice` and `IConfiguration` from entservices-apis, and the `org.rdk.UsbDevice` callsign.
- No backward or forward compatibility guarantees and no migration path are defined (see Open Queries).

## Conformance Testing & Validation

- L1 unit tests: `Tests/L1Tests/tests/test_USBMassStorage.cpp`.
- L2 tests: `Tests/L2Tests/tests/UsbMassStorage_L2Test.cpp`.
- Running tests: see `Tests/README.md` (GitHub workflow job or `act`). A run passes when every gtest case passes; failures are reported per test name.

| Requirement area | Tests |
| :-- | :-- |
| Method registration | L1 `RegisteredMethods` |
| `getDeviceList` | L1 `getdevicelistFailed_*`, `USBMassStorage_Succeed`; L2 `comrpc_getDeviceListAndMount_success`, `comrpc_Multiple_getDeviceListAndMount_success` |
| `getMountPoints` | L1 `getMountPointsFailed_*`, `USBMassStorage_Succeed_MountPoints` |
| `getPartitionInfo` | L1 `getPartitionInfoFail*`, `USBMassStorage_Succeed`; L2 `comrpc_getpartitionInfo_success`, `comrpc_open_failure` |
| Hot-plug mounting and unmounting | L1 `OnDevicePluggedIn`, `OnDevicePluggedOut`; L2 `comrpc_unmount_failure` |
| Mount failures | L1 `getMountPointsFailed_mount_fail`, `getMountPointsFailed_mkdir_fail`; L2 `comrpc_mount_failure` |
| Mount security restrictions | L1 `USBMountSecurityTest` |
| Boot-time mounting, notification subscription management, deactivation | No dedicated test identified |

## Covered Code
- plugin/USBMassStorage.h:
    - USBMassStorage
    - USBMassStorage::Notification
    - USBMassStorage::Notification::Notification
    - USBMassStorage::Notification::~Notification
- plugin/USBMassStorage.cpp:
    - USBMassStorage::USBMassStorage
    - USBMassStorage::~USBMassStorage
    - USBMassStorage::Initialize
    - USBMassStorage::Deinitialize
    - USBMassStorage::Information
    - USBMassStorage::Deactivated
    - USBMassStorage::OnJSONRPCError
    - USBMassStorage::Notification::Activated
    - USBMassStorage::Notification::Deactivated
    - USBMassStorage::Notification::OnDeviceMounted
    - USBMassStorage::Notification::OnDeviceUnmounted
- plugin/USBMassStorageImplementation.h:
    - USBMassStorageImplementation
    - USBMassStorageImplementation::USBDeviceNotification
    - USBMassStorageImplementation::USBDeviceNotification::USBDeviceNotification
    - USBMassStorageImplementation::USBDeviceNotification::~USBDeviceNotification
    - USBMassStorageImplementation::USBDeviceNotification::OnDevicePluggedIn
    - USBMassStorageImplementation::USBDeviceNotification::OnDevicePluggedOut
    - USBMassStorageImplementation::Job
    - USBMassStorageImplementation::Job::Job
    - USBMassStorageImplementation::Job::~Job
    - USBMassStorageImplementation::Job::Create
    - USBMassStorageImplementation::Job::Dispatch
- plugin/USBMassStorageImplementation.cpp:
    - secureUsbMountFlags
    - USBMassStorageImplementation::USBMassStorageImplementation
    - USBMassStorageImplementation::~USBMassStorageImplementation
    - USBMassStorageImplementation::Configure
    - USBMassStorageImplementation::registerEventHandlers
    - USBMassStorageImplementation::Register
    - USBMassStorageImplementation::Unregister
    - USBMassStorageImplementation::Dispatch
    - USBMassStorageImplementation::DeviceMount
    - USBMassStorageImplementation::DispatchMountEvent
    - USBMassStorageImplementation::DispatchUnMountEvent
    - USBMassStorageImplementation::MountDevicesOnBootUp
    - USBMassStorageImplementation::GetDeviceList
    - USBMassStorageImplementation::GetMountPoints
    - USBMassStorageImplementation::GetPartitionInfo
    - USBMassStorageImplementation::OnDevicePluggedIn
    - USBMassStorageImplementation::OnDevicePluggedOut
    - USBMassStorageImplementation::directoryExists
- plugin/USBMassStorage.config:
    - autostart, startuporder, root mode and locator configuration
- plugin/USBMassStorage.conf.in:
    - callsign, precondition, autostart, startuporder, root mode and locator configuration
- plugin/CMakeLists.txt:
    - PLUGIN_USB_MASS_STORAGE_AUTOSTART
    - PLUGIN_USB_MASS_STORAGE_STARTUPORDER
- Tests/L1Tests/tests/test_USBMassStorage.cpp:
    - USBMassStorageTest (getDeviceList, getMountPoints, getPartitionInfo and hot-plug cases)
    - USBMountSecurityTest
- Tests/L2Tests/tests/UsbMassStorage_L2Test.cpp:
    - USBMassStorageTest (comrpc mount, unmount, partition info and failure cases)

---

## Open Queries
- The spec keeps `## Purpose` (required by OpenSpec validation) and also has `## Overview` (required by the spec template).
- Callsign: `USBMassStorage.md` says `org.rdk.USBMassStorage`, `USBMassStorage.conf.in` says `org.rdk.UsbMassStorage`. The spec follows the code; confirm which is intended.
- Notification payload key is `deviceinfo` in code but `deviceInfo` in `USBMassStorage.md`; confirm the intended name.
- Unmount event is `onDeviceUnmounted` in code but `onDeviceUnMounted` in `USBMassStorage.md`; confirm the intended name.
- `USBMassStorage.md` examples show bare arrays as results while its tables show `deviceInfo`, `mountPoints` and `partitionInfo` wrappers; confirm the intended result shape.
- The file system enum includes EXT4 but only VFAT and EXFAT are ever mounted; confirm whether EXT4 support is intended.
- The already-mounted check in `OnDevicePluggedIn` uses an empty device name and so cannot detect a mounted device; confirm intended behavior.
- `getMountPoints` mounts a known but unmounted device, and `getDeviceList` populates its list from `org.rdk.UsbDevice` when empty. These behaviors are not specified here; confirm whether they are part of the contract.
- No default is defined for `PLUGIN_USB_MASS_STORAGE_MODE` in the plugin CMake file; confirm the expected default process mode.
- Numeric values of `ERROR_INVALID_DEVICENAME` and `ERROR_INVALID_MOUNTPOINT` are defined outside this repository.
- No latency, throughput or resource targets exist for mount, unmount or `getPartitionInfo`; confirm whether any are needed.
- No backward or forward compatibility guarantees or migration path are defined; confirm the policy for changes to method names, notification names and payload keys.
- Partition discovery uses a substring match against `/proc/partitions`; confirm whether an exact device-name match is intended.
- `USBMassStorageImplementation::instance` and `USBMassStorageImplementation::GetFileSystemType` are declared but never defined; confirm whether they should be removed.
- Examples in External Interfaces use the table result shapes (`deviceInfo`, `mountPoints`, `partitionInfo` wrappers) and the code payload key `deviceinfo`; confirm against the generated JSON-RPC output.
- No performance, boot-time mounting, subscription management or deactivation tests were identified, and no test results are tracked in the repository.

## References
- `USBMassStorage.md` (generated API documentation)
- `IUSBMassStorage` in https://github.com/rdkcentral/entservices-apis
- OpenSpec change `add-usbmassstorage-spec`

## Change History
- [2026-12-22] - openspec - Initial spec created from change `add-usbmassstorage-spec`.
- [2026-12-22] - openspec-templater - Restructured to match spec template.
- [2026-12-22] - openspec-coverage - Added Overview, architecture diagram and component map, interface types and examples, threat model, versioning scheme, test traceability and inline-method coverage.
