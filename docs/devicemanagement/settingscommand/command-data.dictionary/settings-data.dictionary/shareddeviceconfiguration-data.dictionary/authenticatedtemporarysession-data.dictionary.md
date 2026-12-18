# SettingsCommand.Command.Settings.SharedDeviceConfiguration.AuthenticatedTemporarySession

A dictionary that contains settings for the Authenticated Guest Mode. When turned on, a user can log in with their Managed Apple Account during a temporary session. The system removes the session data when the user logs out.

**Platforms:** iOS 27.3, iPadOS 27.3, Mac Catalyst 27.3

## Properties

### Enabled

- **Type:** `boolean`
- **Required:** Yes

If `true`, the Shared iPad turns on Authenticated Guest Mode.

### UseManagedAccountPasswordAsDevicePasscode

- **Type:** `boolean`
- **Required:** No

If `true`, the device uses the password of the Managed Apple Account as the device passcode during Authenticated Guest Mode. This setting only supports Managed Apple Accounts that use native authentication, not federated authentication.

