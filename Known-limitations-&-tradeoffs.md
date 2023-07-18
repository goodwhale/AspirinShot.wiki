# Known limitations & tradeoffs

For technical reasons, and because the project is still in its infancy, there are certain limitations.
I will try to find better ways to address them: do reach out to talk about it.

* **Maps** won't be rendered.
  * **Workaround**. Rely on `@Environment(\.isAspirinShot)` to replace the Map with an `Image`
* **Videos** won't be rendered.
  * **Workaround**. Rely on `@Environment(\.isAspirinShot)` to replace the Video with an `Image`
* **Keyboard** cannot be featured in the screenshot since it would cover the whole screenshot
  * **Workarounds**.
    * *Opiniated:* a keyboard takes up 50% of your application's design. This is a missed opportunity to highlight the value/design of your application. Rethink the screenshot, show 2 half screens instead of one, add other elements to support the message, etc.
    * *Image:* export keyboards from the [Apple Design Resources](https://developer.apple.com/design/resources/) and add them as an `Image` (use assets localization if necessary)
    * *Old style:* for that particular view, generate screenshots using a more traditional way and insert them as `Image` by taking advantage of assets localization
* **Controls** (Menu, etc.)
  * **Workarounds**.
    * *Image:* use the resources [Apple Design Resources](https://developer.apple.com/design/resources/) to export the missing component and add it as an `Image`
    * *Old style:* for that particular view, generate screenshots using a more traditional way and insert them as `Image` by taking advantage of assets localization
* **Sheets** won't work as they would cover the whole screenshot
  * **Workarounds**
    * Use the `.screenshotAsSheet()` modifier and call `.productBezel(statusBar: .white)` or `.screenshotStatusBar(.white)` to have a status bar
    * *Fullscreen:* Present the view directly (as if it were a full screen overlay)
    * *ZStack:* Create a ZStack manually with the calling view in the background

## Reminder

* If your app uses **AttributedStrings** or **NSLocalizedStrings**, the localization won't work out of the box because of the simulator. But, the package comes with drop-in replacements (`AttributedStrings(envLocalized:)` and `*NSLocalizedStrings(envLocalized:)`). See their doc for more details.