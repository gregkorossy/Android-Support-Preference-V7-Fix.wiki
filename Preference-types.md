## Contents
* [RingtonePreference](#ringtonepreference)
* [DatePickerPreference](#datepickerpreference)
* [TimePickerPreference](#timepickerpreference)

---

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

### Methods & fields
Name | Description
-|-
`setCustomRingtoneRequestCode(int code)` | Sets the request code that will be used to start the file picker activity that the user can use to add new ringtones. Defaults to `0x9000`.
`setPermissionRequestCode(int code)` | Sets the request code that will be used to ask for user permission to save (write) the new ringtone to one of the public external storage directories (only applies to API 23+). Defaults to `0x9001`.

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

---

## DatePickerPreference
_Available since `26.0.1.1`_

A `Preference` that allows the user to choose a date. The date is saved as a string in the usual format of Android: `MM/dd/yyyy` (e.g. 08/31/2017).

### Package

```gradle
implementation 'com.takisoft.fix:preference-v7-datetimepicker:+'
```

### Attributes
Name | Default value | Description
-|-|-
`app:summaryNoDate` | `null` | The summary that should be displayed if no date is selected yet.
`app:summaryDatePattern` | local format | The date pattern that will be used in the summary to format the selected date. If not set, the default format will be used based on the current locale. It can contain the usual formatting characters. See [`SimpleDateFormat`](https://developer.android.com/reference/java/text/SimpleDateFormat.html) for more details.
`android:defaultValue` | `null` | The default value of the preference. It should use the format `MM/dd/yyyy` (e.g. 08/31/2017).

### Methods & fields
Name | Description
-|-
`setDate(int year, int month, int day)` | Sets and persists the desired date. The month uses the usual numbering from [`Calendar`](https://developer.android.com/reference/java/util/Calendar.html#MONTH) (so January = 0, February = 1, etc.).
`PATTERN` | The pattern that is used for parsing the default value.
`FORMAT` | The date format that can be used to convert the saved value to [`Date`](https://developer.android.com/reference/java/util/Date.html) objects.

### Example
```xml
<DatePickerPreference
    android:key="pref_date"
    android:persistent="true"
    android:summary="Selected date: %s"
    android:title="DatePickerPreference"
    app:summaryNoDate="Select a date" />
```