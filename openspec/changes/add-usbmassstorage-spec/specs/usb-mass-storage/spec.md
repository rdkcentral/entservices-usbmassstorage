# Spec Delta

## Purpose

Defines the externally visible behavior of the USBMassStorage Thunder plugin: mounting USB mass storage devices reported by the USBDevice plugin, exposing device, mount point and partition information over JSON-RPC, and notifying clients when devices are mounted or unmounted.

## ADDED Requirements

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
