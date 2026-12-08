# DeviceInformationCommand.Command.Queries

An array of query dictionaries to get information about a device.

**Platforms:** iOS 4.0, iPadOS 4.0, Mac Catalyst 4.0, macOS 10.7, tvOS 9.0, visionOS 1.1, watchOS 10.0

## Properties

### AccessibilitySettings

- **Type:** `string`
- **Required:** No

The key to get the current state of settable accessibility settings.

Available: iOS 16+ | iPadOS 16+ | watchOS 10+

### ActiveManagedUsers

- **Type:** `string`
- **Required:** No

The key to get an array of directory GUIDs for logged-in managed users. Requires the Device Information access right.

Available: macOS 10.11+

### AppAnalyticsEnabled

- **Type:** `string`
- **Required:** No

The key to determine whether the device is sharing app analytics. Requires the Device Information access right.

Available: iOS 9.3+ | iPadOS 9.3+ | visionOS 1.1+ | watchOS 10+

### AuthenticatedTemporarySession

- **Type:** `string`
- **Required:** No

If `true`, Authenticated Guest Mode is turned on.

Available: iOS 27.3+ | iPadOS 27.3+

### AutoSetupAdminAccounts

- **Type:** `string`
- **Required:** No

The key to get the contents of [DeviceInformationResponse.QueryResponses.AutoSetupAdminAccountsItem](/documentation/devicemanagement/deviceinformationresponse/queryresponses-data.dictionary/autosetupadminaccountsitem), which Setup Assistant automatically creates during enrollment. Requires the Device Information access right.

Available: macOS 10.11+

### AvailableDeviceCapacity

- **Type:** `string`
- **Required:** No

The key to get the available capacity. Requires the Device Information access right.

Available: iOS 4+ | iPadOS 4+ | macOS 10.7+ | visionOS 1.1+ | watchOS 10+

### AwaitingConfiguration

- **Type:** `string`
- **Required:** No

The key to determine whether the device is waiting for a [Device Configured](/documentation/devicemanagement/device-configured-command) command or [User Configured](/documentation/devicemanagement/user-configured-command) command to continue through Setup Assistant on the device channel or user channel, respectively.

Available: iOS 9+ | iPadOS 9+ | macOS 10.11+ | tvOS 10.2+ | visionOS 2+ | watchOS 10+

### BatteryLevel

- **Type:** `string`
- **Required:** No

The key to get the battery level. Requires the Device Information access right.

Available: iOS 5+ | iPadOS 5+ | macOS 13.3+ | visionOS 1.1+ | watchOS 10+

### BluetoothMAC

- **Type:** `string`
- **Required:** No

The key to get the Bluetooth media access control (MAC) address. Requires the Network Information access right.

Available: iOS 4+ | iPadOS 4+ | macOS 10.7+ | tvOS 9+ | visionOS 1.1+

### BuildVersion

- **Type:** `string`
- **Required:** No

The key to get the operating system version. Requires the Device Information access right.

### CarrierSettingsVersion

- **Type:** `string`
- **Required:** No





Removed: iOS 26+ | iPadOS 26+

### CellularTechnology

- **Type:** `string`
- **Required:** No

The key to get the cellular technology type. Requires the Device Information access right.

Available: iOS 4.2.6+ | iPadOS 4.2.6+

### CurrentCarrierNetwork

- **Type:** `string`
- **Required:** No





Removed: iOS 26+ | iPadOS 26+

### CurrentMCC

- **Type:** `string`
- **Required:** No





Removed: iOS 26+ | iPadOS 26+

### CurrentMNC

- **Type:** `string`
- **Required:** No





Removed: iOS 26+ | iPadOS 26+

### DataRoamingEnabled

- **Type:** `string`
- **Required:** No

The key to determine whether the system enabled data roaming on the device. Requires the Network Information access right.

Available: iOS 5+ | iPadOS 5+

### DeviceCapacity

- **Type:** `string`
- **Required:** No

The key to get the device’s total capacity. Requires the Device Information access right.

Available: iOS 4+ | iPadOS 4+ | macOS 10.7+ | visionOS 1.1+ | watchOS 10+

### DeviceID

- **Type:** `string`
- **Required:** No

The key to get the device ID. Requires the Device Information access right.

Available: tvOS 9+

### DeviceName

- **Type:** `string`
- **Required:** No

The key to get the device name. Requires the Device Information access right.

### DevicePropertiesAttestation

- **Type:** `string`
- **Required:** No

The key to get an attestation of the device’s properties. See the hardware requirements for attestation below.

Available: iOS 16+ | iPadOS 16+ | macOS 14+ | tvOS 16+ | visionOS 1.1+ | watchOS 10+

### DiagnosticSubmissionEnabled

- **Type:** `string`
- **Required:** No

The key to determine whether the system enabled the diagnostic submission setting on the device. Requires the Device Information access right.

Available: iOS 9.3+ | iPadOS 9.3+ | visionOS 1.1+ | watchOS 10+

### EACSPreflight

- **Type:** `string`
- **Required:** No

The key to determine whether the device can perform an [EraseDeviceCommand](/documentation/devicemanagement/erasedevicecommand) using Erase All Content and Settings (EACS).

Available: macOS 13.3+

### EASDeviceIdentifier

- **Type:** `string`
- **Required:** No

The key to get the device identifier for Exchange ActiveSync (EAS). Requires the Device Information access right.

Available: iOS 7+ | iPadOS 7+ | visionOS 1.1+

### EstimatedResidentUsers

- **Type:** `string`
- **Required:** No

The key to get the estimated number of users that can use this Shared iPad device, according to the available space of the device and each user’s quota. Requires the Device Information access right.

Available: iOS 14+ | iPadOS 14+

### EthernetMAC

- **Type:** `string`
- **Required:** No

The key to get the primary Ethernet MAC address. Requires the Network Information access right.

Available: macOS 10.7+

### HasBattery

- **Type:** `string`
- **Required:** No

The key to determine whether the device has an internal battery.

Available: macOS 13.3+

### HostName

- **Type:** `string`
- **Required:** No

The key to get the hostname.

Available: macOS 10.11+

### ICCID

- **Type:** `string`
- **Required:** No





Removed: iOS 26+ | iPadOS 26+

### IMEI

- **Type:** `string`
- **Required:** No





Removed: iOS 26+ | iPadOS 26+

### IsActivationLockEnabled

- **Type:** `string`
- **Required:** No

The key to determine whether the system enabled Activation Lock on the device. Requires the Device Information access right. Available as of iOS 7 and macOS 10.15, and deprecated in iOS 16 and macOS 13.

Available: iOS 7+ | iPadOS 7+ | macOS 10.15+ | watchOS 10+
Deprecated: iOS 16+ | iPadOS 16+ | macOS 13+ | watchOS 10+

### IsActivationLockSupported

- **Type:** `string`
- **Required:** No

The key to determine whether the device supports Activation Lock. Also see `IsActivationLockManageable` in [SecurityInfoResponse.SecurityInfo.ManagementStatus](/documentation/devicemanagement/securityinforesponse/securityinfo-data.dictionary/managementstatus-data.dictionary).

Available: macOS 10.15+

### IsAppleSilicon

- **Type:** `string`
- **Required:** No

The key to determine whether the device is a Mac with Apple silicon (for example, an Apple M1 chip).

Available: macOS 12+

### IsCloudBackupEnabled

- **Type:** `string`
- **Required:** No

The key to determine whether the system enabled iCloud Backup on the device. Requires the Device Information access right.

Available: iOS 7.1+ | iPadOS 7.1+ | visionOS 1.1+

### IsDeviceLocatorServiceEnabled

- **Type:** `string`
- **Required:** No

The key to determine whether the system enabled a device locator service such as Find My on the device. Requires the Device Information access right.

Available: iOS 7+ | iPadOS 7+ | visionOS 1.1+ | watchOS 10+

### IsDoNotDisturbInEffect

- **Type:** `string`
- **Required:** No

The key to determine whether the device is in Do Not Disturb (DND) mode. Requires the Device Information access right.

Available: iOS 7+ | iPadOS 7+ | visionOS 1.1+ | watchOS 10+

### IsMDMLostModeEnabled

- **Type:** `string`
- **Required:** No

The key to determine whether the system enabled Managed Lost Mode on the device. Requires the Device Information access right.

Available: iOS 9.3+ | iPadOS 9.3+ | watchOS 10+

### IsMultiUser

- **Type:** `string`
- **Required:** No

The key to determine whether the device is a Shared iPad. Requires the Device Information access right.

Available: iOS 9.3+ | iPadOS 9.3+

### IsNetworkTethered

- **Type:** `string`
- **Required:** No

The key to determine whether the device is network-tethered. Requires the Network Information access right.

Available: iOS 10.3+ | iPadOS 10.3+

### IsRoaming

- **Type:** `string`
- **Required:** No





Removed: iOS 26+ | iPadOS 26+

### IsSupervised

- **Type:** `string`
- **Required:** No

The key to determine whether the device is supervised. Requires the Device Information access right.

Available: iOS 6+ | iPadOS 6+ | macOS 10.15+ | tvOS 9+ | visionOS 1.1+ | watchOS 10+

### iTunesStoreAccountHash

- **Type:** `string`
- **Required:** No

The key to get a hash of the logged-in iTunes Store account. Also see [GetVppUserRequest](/documentation/devicemanagement/getvppuserrequest). Requires the App Installation access right.

Available: iOS 8+ | iPadOS 8+ | macOS 10.10+ | tvOS 9+ | watchOS 10+

### iTunesStoreAccountIsActive

- **Type:** `string`
- **Required:** No

The key to determine whether the iTunes Store account is active. Requires the App Installation access right.

Available: iOS 7+ | iPadOS 7+ | macOS 10.9+ | tvOS 9+ | watchOS 10+

### LastCloudBackupDate

- **Type:** `string`
- **Required:** No

The key to get the date of the most-recent iCloud backup.

Available: iOS 8+ | iPadOS 8+ | visionOS 1.1+

### LocalHostName

- **Type:** `string`
- **Required:** No

The key to get the local hostname from Bonjour.

Available: macOS 10.11+

### ManagedAppleIDDefaultDomains

- **Type:** `string`
- **Required:** No

The key to get the list of domains that the device suggests on the Shared iPad login screen.

Available: iOS 16+ | iPadOS 16+

### MaximumResidentUsers

- **Type:** `string`
- **Required:** No

The key to get the maximum number of users that can use this Shared iPad device. In iOS 13.4 and later, this value is always `32`. Requires the Device Information access right.

Available: iOS 9.3+ | iPadOS 9.3+

### MDMOptions

- **Type:** `string`
- **Required:** No

The key to get the contents of [SettingsCommand.Command.Settings.MDMOptions.MDMOptions](/documentation/devicemanagement/settingscommand/command-data.dictionary/settings-data.dictionary/mdmoptions-data.dictionary/mdmoptions-data.dictionary).

Available: iOS 7+ | iPadOS 7+ | macOS 11+ | tvOS 9+ | visionOS 1.1+ | watchOS 10+

### MEID

- **Type:** `string`
- **Required:** No





Removed: iOS 26+ | iPadOS 26+

### Model

- **Type:** `string`
- **Required:** No

The key to get the model. Requires the Device Information access right.

Available: iOS 4+ | iPadOS 4+ | macOS 10.7+ | tvOS 9+ | watchOS 10+

### ModelName

- **Type:** `string`
- **Required:** No

The key to get the model name, such as **. Requires the Device Information access right.

### ModelNumber

- **Type:** `string`
- **Required:** No

The key to get the device’s hardware model number, including region info, such as `MK1A3LL/A`. Requires the Device Information access right. Requires a Mac with Apple silicon for macOS.

Available: iOS 16.4+ | iPadOS 16.4+ | macOS 13.3+ | tvOS 16.4+ | visionOS 1.1+ | watchOS 10+

### ModemFirmwareVersion

- **Type:** `string`
- **Required:** No

The key to get the modem firmware version. Requires the Device Information access right.

Available: iOS 4+ | iPadOS 4+

### OnlineAuthenticationGracePeriod

- **Type:** `string`
- **Required:** No

The key to get the grace period for Shared iPad online authentication (in days).

Available: iOS 16+ | iPadOS 16+

### OrganizationInfo

- **Type:** `string`
- **Required:** No

The key to get the contents of [SettingsCommand.Command.Settings.OrganizationInfo.OrganizationInfo](/documentation/devicemanagement/settingscommand/command-data.dictionary/settings-data.dictionary/organizationinfo-data.dictionary/organizationinfo-data.dictionary).

Available: iOS 7+ | iPadOS 7+ | macOS 10.11+ | tvOS 9+ | visionOS 1.1+ | watchOS 10+

### OSUpdateSettings

- **Type:** `string`
- **Required:** No





Removed: macOS 27+

### OSVersion

- **Type:** `string`
- **Required:** No

The key to get the operating system version. Requires the Device Information access right.

### PersonalHotspotEnabled

- **Type:** `string`
- **Required:** No

The key to determine whether the system enabled Personal Hotspot on the device, which isn’t available for all carriers. Requires the Network Information access right.

Available: iOS 7+ | iPadOS 7+

### PhoneNumber

- **Type:** `string`
- **Required:** No





Removed: iOS 26+ | iPadOS 26+

### PINRequiredForDeviceLock

- **Type:** `string`
- **Required:** No

The key to determine whether the [DeviceLockCommand](/documentation/devicemanagement/devicelockcommand) requires a PIN.

Available: macOS 11+

### PINRequiredForEraseDevice

- **Type:** `string`
- **Required:** No

The key to determine whether the [EraseDeviceCommand](/documentation/devicemanagement/erasedevicecommand) requires a PIN.

Available: macOS 11+

### ProductName

- **Type:** `string`
- **Required:** No

The key to get the product name, such as **. Requires the Device Information access right.

### ProvisioningUDID

- **Type:** `string`
- **Required:** No

The key to get the device identifier for provisioning profiles. This value differs from the UDID for a Mac with Apple silicon.

Available: macOS 11.3+

### PushToken

- **Type:** `string`
- **Required:** No

The key to get the push token for the current user-channel connection. The MDM server ignores this query for the device channel. Requires the Device Information access right.

Available: iOS 9.3+ | iPadOS 9.3+ | macOS 10.12+

### QuotaSize

- **Type:** `string`
- **Required:** No

The key to get the quota size for each user on this Shared iPad device. Requires the Device Information access right.

Available: iOS 13.4+ | iPadOS 13.4+

### ResidentUsers

- **Type:** `string`
- **Required:** No

The key to get the number of users currently on this Shared iPad device. Requires the Device Information access right.

Available: iOS 13.4+ | iPadOS 13.4+

### SerialNumber

- **Type:** `string`
- **Required:** No

The key to get the serial number. Requires the Device Information access right.

### ServiceSubscriptions

- **Type:** `string`
- **Required:** No

The key to get the contents of [DeviceInformationResponse.QueryResponses.ServiceSubscriptionProperty](/documentation/devicemanagement/deviceinformationresponse/queryresponses-data.dictionary/servicesubscriptionproperty). Requires the Network Information access right.

Available: iOS 12+ | iPadOS 12+

### SIMCarrierNetwork

- **Type:** `string`
- **Required:** No




Removed: iOS 5+ | iPadOS 5+

### SkipLanguageAndLocaleSetupForNewUsers

- **Type:** `string`
- **Required:** No

The key to determine whether the system skips the language and country/region panes for new users on Shared iPad.

Available: iOS 16.2+ | iPadOS 16.2+

### SoftwareUpdateDeviceID

- **Type:** `string`
- **Required:** No



Removed: subscribe to the declarative management `softwareupdate.device-id` status item.



Removed: iOS 27+ | iPadOS 27+ | macOS 27+ | visionOS 27+

### SoftwareUpdateSettings

- **Type:** `string`
- **Required:** No



Removed: use the declarative management `com.apple.configuration.softwareupdate.settings` configuration to set values.



Removed: iOS 27+ | iPadOS 27+

### SubscriberCarrierNetwork

- **Type:** `string`
- **Required:** No





Removed: iOS 26+ | iPadOS 26+

### SubscriberMCC

- **Type:** `string`
- **Required:** No





Removed: iOS 26+ | iPadOS 26+

### SubscriberMNC

- **Type:** `string`
- **Required:** No





Removed: iOS 26+ | iPadOS 26+

### SupplementalBuildVersion

- **Type:** `string`
- **Required:** No

The key to get the build version for the currently installed Background Security Improvement. If there’s no installed Background Security Improvement, this value is the same as `BuildVersion`. Requires the Device Information access right.

Available: iOS 16.1+ | iPadOS 16.1+ | macOS 13+ | tvOS 16.1+ | visionOS 1.1+ | watchOS 10+

### SupplementalOSVersionExtra

- **Type:** `string`
- **Required:** No

The key to get the OS update Background Security Improvement version letter, if a Background Security Improvement update is installed. Requires the Device Information access right.

Available: iOS 16.1+ | iPadOS 16.1+ | macOS 13+ | tvOS 16.1+ | visionOS 1.1+ | watchOS 10+

### SupportsiOSAppInstalls

- **Type:** `string`
- **Required:** No

The key to determine whether the macOS device supports iOS or iPadOS app installs.

Available: macOS 11+

### SupportsLOMDevice

- **Type:** `string`
- **Required:** No

The key to determine whether the device can receive `PowerON`, `PowerOFF`, and `Reset` commands from a lights-out management (LOM) controller.

Available: macOS 11+

### SystemIntegrityProtectionEnabled

- **Type:** `string`
- **Required:** No

The key to determine whether the system enabled System Integrity Protection on the device. Requires the Device Information access right, and is available in macOS 10.12 and later.

Available: macOS 10.12+

### TemporarySessionOnly

- **Type:** `string`
- **Required:** No

The key to determine whether the device allows only temporary sessions.

Available: iOS 14.5+ | iPadOS 14.5+

### TemporarySessionTimeout

- **Type:** `string`
- **Required:** No

The key to get the timeout interval for the temporary session.

Available: iOS 14.5+ | iPadOS 14.5+

### TimeZone

- **Type:** `string`
- **Required:** No

The key to get the current Internet Assigned Numbers Authority (IANA) time zone database name. Requires the Device Information access right.

Available: iOS 14+ | iPadOS 14+ | macOS 26+ | tvOS 14+ | visionOS 2+ | watchOS 10+

### UDID

- **Type:** `string`
- **Required:** No

The key to get the unique identifier of the device.

### UseManagedAccountPasswordAsDevicePasscode

- **Type:** `string`
- **Required:** No

If `true`, the password of the Managed Apple Account is used as the device passcode.

Available: iOS 27.3+ | iPadOS 27.3+

### UserSessionTimeout

- **Type:** `string`
- **Required:** No

The key to get the timeout interval for the user session.

Available: iOS 14.5+ | iPadOS 14.5+

### VoiceRoamingEnabled

- **Type:** `string`
- **Required:** No





Removed: iOS 26+ | iPadOS 26+

### WiFiMAC

- **Type:** `string`
- **Required:** No

The key to get the Wi-Fi MAC address. Requires the Network Information access right.

