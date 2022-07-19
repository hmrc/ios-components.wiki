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

# Installation from Bitrise

In the artifacts folder of a successful run of the workflow `build_CompanionApp` follow these steps on an IOS device:

1: Tap `Download` on `CompanionApp.ipa`

![Install_IPA_1@0 5x](https://user-images.githubusercontent.com/206081/179701385-a5def625-1826-423d-acf9-144418a27378.jpg)


2: Tap `Install app` button

![Install_IPA_2@0 5x](https://user-images.githubusercontent.com/206081/179701393-fd3cf3f5-cfcf-4286-aabe-e985b4e14aa0.jpg)


3: Tap `Install` on pop-up dialog

![Install_IPA_3](https://user-images.githubusercontent.com/206081/179700819-6248196a-be17-4f2d-8385-87e54973b690.jpg)


4: Switch to iOS Springboard to see Components app has been added to your device


