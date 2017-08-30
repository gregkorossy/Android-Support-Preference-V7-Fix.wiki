## RingtonePreference
_Available since `26.0.1.1`_

A `Preference` that allows the user to choose a ringtone from those on the device. The chosen ringtone's URI will be persisted as a string.

If the user chooses the "Default" item, the saved string will be one of `DEFAULT_RINGTONE_URI`, `DEFAULT_NOTIFICATION_URI`, or `DEFAULT_ALARM_ALERT_URI`. If the user chooses the "Silent" item, the saved string will be an empty string.

> Copied from [https://developer.android.com/reference/android/preference/RingtonePreference.html](https://developer.android.com/reference/android/preference/RingtonePreference.html)

### Package

```gradle
implementation 'com.takisoft.fix:preference-v7-ringtone:+'
```

### Attributes
Name | Default value | Description
-|-|-
`android:ringtoneType` | `ringtone` | The sound type(s) that are shown in the picker.
`android:showDefault` | `true` | Whether to a show an item for the default sound/ringtone.
`android:showSilent` | `true` | Whether to a show an item for 'Silent'.
`app:showAdd` | `true` | Sets whether to show an item for 'Add new ringtone'. It requires the application to declare the `android.permission.WRITE_EXTERNAL_STORAGE` permission in the manifest. If that permission is not declared, the 'Add new ringtone' item will not be displayed in the list.

### Methods
Name | Description
-|-
`setCustomRingtoneRequestCode(int)` | Sets the request code that will be used to start the file picker activity that the user can use to add new ringtones. Defaults to `0x9000`.
`setPermissionRequestCode(int)` | Sets the request code that will be used to ask for user permission to save (write) the new ringtone to one of the public external storage directories (only applies to API 23+). Defaults to `0x9001`.

### Example
```xml
<RingtonePreference
    android:dialogTitle="Perfect ringtone"
    android:key="pref_ringtone"
    android:persistent="true"
    android:ringtoneType="ringtone"
    android:showDefault="true"
    android:showSilent="true"
    android:summary="Select a nice ringtone"
    android:title="RingtonePreference"
    app:showAdd="true" />
```