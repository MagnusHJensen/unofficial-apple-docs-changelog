# AccountSubscribedCalendar

The declaration to configure a subscribed calendar.

**Platforms:** iOS 15.0, iPadOS 15.0, Mac Catalyst 15.0, macOS 14.0, visionOS 1.1

## Properties

### AuthenticationCredentialsAssetReference

- **Type:** `string`
- **Required:** No

The identifier of an asset declaration that contains the credentials for this account to authenticate with a calendar server. Set the corresponding asset type to `CredentialUserNameAndPassword`.

### CalendarURL

- **Type:** `string`
- **Required:** Yes

The URL of the subscribed calendar, which needs to start with `https://`.

### VisibleName

- **Type:** `string`
- **Required:** No

The name that apps show to the user for this calendar account. If not present, the system generates a suitable default.

## Discussion

Specify `com.apple.configuration.account.subscribed-calendar` as the declaration type.

### Updating accounts

When the device applies an updated configuration to an existing account, the device has to recreate the account (remove the old one and add a new one) when significant properties of the account change. That process discards any data in the existing account, and the new account reloads the data from the server. The device does an in-place account update when there are no changes to the significant properties, and it preserves the existing account data. The device recreates the account when updating if any of the following significant properties in the configuration change:

- `CalendarURL`
- `UserName` in `AuthenticationCredentialsAssetReference`

### Transition account profiles to declarative device management

A declarative account configuration can take control of an account installed using a profile payload, provided the accounts are the same. This avoids the need to first remove the profile and its account, before installing the declarative equivalent. Only accounts installed using device management can be migrated.

The device detects if an account configuration can be migrated by comparing properties of the new account configuration with those of any accounts of the same type installed using a profile. Control is only migrated to declarative device management when there is exactly one match for the account properties. The account properties checked are:

- `CalendarURL`
- `UserName` in `AuthenticationCredentialsAssetReference`

When declarative device management takes control of an account, the following occurs:

1. The existing account is updated in-place with the configuration properties, without loss of account data or the need to resend account data.
2. Any attempt to update the account via the profile payload fails.
3. Removing the profile doesn’t remove an account controlled by declarative device management.

### Configuration availability

### Configuration example

This configuration subscribes to a calendar feed.

```json
{
    "Type": "com.apple.configuration.account.subscribed-calendar",
    "Identifier": "EB13EE2B-5D63-4EBA-810F-5B81D07F5017",
    "ServerToken": "E180CA9A-F089-4FA3-BBDF-94CC159C4AE8",
    "Payload": {
        "VisibleName": "Company Holidays",
        "CalendarURL": "https://calendar.example.com/holidays.ics/"
    }
}
```

