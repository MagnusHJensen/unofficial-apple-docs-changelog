# StatusAccountListExchangeAccountObject

An Exchange account.

**Platforms:** iOS 16.0, iPadOS 16.0, Mac Catalyst 16.0, macOS 13.0, visionOS 1.1

## Properties

### _removed

- **Type:** `boolean`
- **Required:** No
- **Default:** `false`

If `true`, the device has removed the account and the status item object only contains this key and the `identifier` key.

### are-calendars-enabled

- **Type:** `boolean`
- **Required:** No

A Boolean value that indicates whether the Calendar app displays calendars and events for this account.

### are-contacts-enabled

- **Type:** `boolean`
- **Required:** No

A Boolean value that indicates whether the Contacts app displays contacts for this account.

### are-notes-enabled

- **Type:** `boolean`
- **Required:** No

A Boolean value that indicates whether the Notes app displays notes for this account.

### are-reminders-enabled

- **Type:** `boolean`
- **Required:** No

A Boolean value that indicates whether the Reminders app displays reminders for this account.

### declaration-identifier

- **Type:** `string`
- **Required:** No

The identifier of the declaration that installed the account. Only present if a declaration installed the account.

### graph-migration-state

- **Type:** `StatusAccountListExchangeGraphMigrationStateObject`
- **Required:** No

The state of this account’s data migration from Exchange Web Services to the Microsoft Graph API. Each key is only present when the device reports a migration state for the corresponding data.

Available: macOS 27.3+

### graph-support

- **Type:** `string`
- **Required:** No
- **Allowed Values:** `unknown`, `supported`, `unsupported`

Indicates if the account’s mailbox supports the Microsoft Graph API. This key is present only for an account that uses Exchange Web Services. The support has the following values:

- `unknown`: The device hasn’t classified the mailbox.
- `supported`: The mailbox supports the Microsoft Graph API.
- `unsupported`: The mailbox doesn’t support the Microsoft Graph API.

The device can reclassify a mailbox later, so `unsupported` isn’t permanent.

Available: macOS 27.3+

### hostname

- **Type:** `string`
- **Required:** No

The server host name for the account.

### identifier

- **Type:** `string`
- **Required:** Yes

The unique identifier for the account.

### is-mail-enabled

- **Type:** `boolean`
- **Required:** No

A Boolean value that indicates whether the Mail app displays mail for this account.

### port

- **Type:** `integer`
- **Required:** No

The server port for the account.

### protocol-type

- **Type:** `string`
- **Required:** No
- **Allowed Values:** `EAS`, `EWS`, `Graph`

The protocol the account uses to communicate with the Exchange server, with the following possible values:

- `EAS`: Exchange ActiveSync
- `EWS`: Exchange Web Services
- `Graph`: Microsoft Graph API

Available: iOS 27.3+ | iPadOS 27.3+ | macOS 27.3+ | visionOS 27.3+

### username

- **Type:** `string`
- **Required:** No

The user name for the account.

### visible-name

- **Type:** `string`
- **Required:** No

The name of the account.

## Topics

### Objects

- [StatusAccountListExchangeGraphMigrationStateObject](/documentation/devicemanagement/statusaccountlistexchangegraphmigrationstateobject) - The state of this account’s data migration from Exchange Web Services to the Microsoft Graph API. Each key is only present when the device reports a migration state for the corresponding data.

