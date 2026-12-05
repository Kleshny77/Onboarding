# SwiftUI Onboarding

[Русский](README.md) · **English**

A small iOS prototype of a multi-page onboarding flow. Three screens introduce Apple devices. Swipe through the cards or move between them with the **Next** button.

The interface uses SwiftUI and a `TabView`. The cards are defined in [PageModel.swift](Onboarding/PageModel.swift). **Skip** and **Continue** show the intended exit points from the prototype flow.

## Run

Open [Onboarding.xcodeproj](Onboarding.xcodeproj) in Xcode and run it on an iOS 17.2 or later simulator. Swipe through the cards on the first screen and check that **Next** updates the title and background color.
