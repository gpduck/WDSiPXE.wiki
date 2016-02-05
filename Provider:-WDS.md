## Device Properties

| Name               | Value         | Format            |
|-------------------:|-------------- |-------------------|
| Device ID Property | WDS.Device.ID | 00-00-00-00-00-00 |

**URL Example**  
http://localhost/TemplateName/00-11-22-33-44-55

This will locate a device with WDS.Device.ID set to 00-11-22-33-44-55 in the wdssdc.ini file and use it's values to generate /Views/TemplateName.cshtml.

## AppSettings

| Name                  | Definition                               | Mandatory            | Value/Example    |
|-----------------------|------------------------------------------|-----------           |------------------|
| DeviceRepository      | Configures the type of repository to use.| true                 | WDS              |
| WDS.RemoteInstallPath | Path to the RemoteInstall folder.        | false<sup>[1]</sup>  | e:\RemoteInstall |

<sup>[1]</sup> If not specified, the repository will use the value configured in the registry to locate the RemoteInstall folder.  Manually configuring this value should only be done for testing purposes.

## Details

The WDS provider uses the wdssdc.ini file found in your remote install folder (by default `c:\RemoteInstall\Stores\wdssdc\wdssdc.ini`).  The lookup value will be the MAC address of the staged device in the format `00-11-22-33-44-55`.  All the values present in the device's section will be added to the @Model in the template.  In addition, the `WDS.Device.ID` value will be duplicated as `ID` for convenience.