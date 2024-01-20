![SYM_GitHub_Card](https://github.com/setup-your-mac/Setup-Your-Mac/assets/24623109/5afeba3a-8155-497d-8058-7f85c361d023)

# Introduction

Apple’s [Automated Device Enrollment](https://support.apple.com/en-gb/HT204142) helps streamline Mobile Device Management (MDM) enrollment and device Supervision during activation, enabling IT to manage enterprise devices with “zero touch.”

Setup Your Mac aims to simplify initial device configuration by leveraging [swiftDialog](https://github.com/swiftDialog/swiftDialog/wiki) and Jamf Pro Policy [Custom Events](https://docs.jamf.com/jamf-pro/documentation/Policy_Management.html?hl=custom%2Cevent#ID-0001f43f) to allow end-users to self-complete Mac setup post-enrollment.

# About
<details>
<summary>

## swiftDialog

</summary>

Bart Reardon has provided the Mac Admin community [swiftDialog](https://github.com/swiftDialog/swiftDialog/wiki), an open-source utility written in SwiftUI — which requires macOS Monterey 12, or later — that displays a popup dialog which can include content-rich messages for your end-users.

While Bart is fond of saying that swfitDialog itself has “[no brains](https://youtu.be/OcMB_9w3Q5Q?si=mvvGRXv0p1DrxX0l&t=221),” swiftDialog can return various values from user input, on which your script can act and continue processing.

The project is available on [GitHub](https://github.com/swiftDialog/swiftDialog/wiki), and Bart has an extensive Wiki with detailed examples.

Additionally, there’s built-in help when you need a quick answer:

`dialog --help`
</details>

<details>
<summary>

## Setup Your Mac

</summary>

Setup Your Mac is a [3,000 plus line Bash script](https://github.com/setup-your-mac/Setup-Your-Mac/blob/main/Setup-Your-Mac-via-Dialog.bash) which was originally inspired by [Adam’s code](https://github.com/acodega/dialog-scripts/blob/main/MDMAppsDeploy.sh) and then [James’ code](https://github.com/smithjw/swiftEnrolment), on which it still relies.

|Setup Your Mac (1.13.0) screencast (02:00; no audio; edited for time)|
|---|
|[![Setup Your Mac (1.13.0) screencast (02:00; no audio; edited for time)](https://i.vimeocdn.com/video/1743520062-4cd1b44d9551fdcefe203916e1d76022e38d3cfa55050acdecaadebfb8429cbf-d_640)](https://vimeo.com/877821811 "Setup Your Mac (1.13.0) screencast (02:00; no audio; edited for time)")|
</p>
</details>

<details>
<summary>

## SYM-Helper

</summary>

SYM-Helper a standalone macOS app, written by [Leslie Helou](https://github.com/big-rat/), which makes the always tedious work of building your custom `policyJSON` an absolute delight!

But Leslie didn’t stop there: Many variables — but not all — can be modified or toggled in SYM-Helper.

|Setup Your Mac with SYM-Helper (22:49)|
|---|
|[![Setup Your Mac with SYM-Helper (22:49)](https://i.vimeocdn.com/video/1774627023-12de97b4fc736e6f130e2c65222d754a79e36e4680e5989e09714348dc6ad2b2-d_640)](https://vimeo.com/898117682 "Setup Your Mac with SYM-Helper (22:49)")|
|Music: Bensound.com/royalty-free-music (License code: SL9XDAB28DEXQSON)|
</p>
</details>


# Getting Started

Please use the navigation to the right to get started.

# Resources

Historical documentation is available at [https://snelson.us/sym](https://snelson.us/sym).

# Contributors

Thanks to all our [contributors](https://github.com/setup-your-mac/Setup-Your-Mac/blob/1.14.0/CONTRIBUTORS.md) and especially the `sym-devs` …

> ## `sym-devs`
> A special thanks to the following individuals who have been _**absolutely, positively indispensable**_ during the ongoing development of Setup Your Mac.
>
> Thank you, thank you, thank you: [Bart](https://github.com/bartreardon/), [Leslie](https://github.com/BIG-RAT), [Andrew](https://github.com/drtaru/), [Rob](https://github.com/robjschroeder/) and [Andrew](https://github.com/TechTrekkie/).

([Learn how you can contribute](https://github.com/setup-your-mac/Setup-Your-Mac/blob/1.14.0/CONTRIBUTING.md#how-you-can-contribute).)
