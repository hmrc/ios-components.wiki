# Bitrise

Add the device on Bitrise at https://app.bitrise.io/me/profile#/test_devices

e.g.
```
iPhone SE 2nd gen (Steve)
00008022-00040D0446D1402E
```

# Match

In the local folder where you've downloaded the `ios-components` components repo run:
```
fastlane register_new_device
```
then enter the device name and UDID (matching those used for Bitrise above) and use `service_ngc.digital_ddcw@digital.hmrc.gov.uk` when prompted for credentials
