# Designing your screenshots

To create a custom screenshot, you'll usually want to:
* start from a simple `ScreenshotView` (recommended), or create a entirely custom view from scratch and use the `.screenshotFrame()` modifier
* put a view of yours in it, scale it down, wrap it in a bezel (realistic or custom device frame)
* add some text

Just create a file for your screenshot called `FirstScreenshotView.swift` and put this in it:

```swift
#if DEBUG
import SwiftUI
import AspirinShot

extension Screenshot {
    static let first = Screenshot("First Screenshot")
}

struct FirstScreenshotView: View {
    var body: some View {
        ScreenshotView {
          // The design of your screenshot
          VStack {
            Text("An app you'll love!")
            ContentView() // Replace with a view in your app
              .productBezel() // Frame it
              .scaleEffect(0.7) // Scale it, add a title, make it shine!
          }
        }
        // Set environment values
        .environment(\.managedObjectContext, PersistenceController.screenshots.viewContext)
        .environment(\.isProUser, true)
        .environmentObject(ViewModel())
    }
}

struct FirstScreenshotView_Previews: PreviewProvider {
    static var previews: some View {
        ScreenshotPreviews(.first, in: "fr") {
            FirstScreenshotView()
        }
    }
}
#endif
```

> 💡 Wrap all content of your screenshot-related files in `#if DEBUG … #endif` statements so that it doesn't end up in production.

## Key Objects

There's a couple of objets you need or can use to make your life easier.

To adjust your designs to the App Store requirements:
* `DisplaySize`: eg 5.5 inch, 6.5 inch, etc.
* `Orientation`: portrait/landscape
* `ScreenshotFormat` a combination of `DisplaySize` and `Orientation`

To declare your screenshots:
* `Screenshot`: a simple definition of a screenshot. It requires a *name* (used for display when browsing the gallery) and one or more `ScreenshotFormat`.

To wrap your views in nice frames:
* `Model`: eg iPhone14, iPad11Pro
* `Bezel`: a combination of `Model`, color (device color) and `Orientation`

### About ScreenshotFormat and Display Sizes

You can use the `.screenFormat` environment variable to control your design easily between the different formats of your screenshot.

For instance, you can use its platform to change default values, or the displaySize to adjust the layout.

```swift
private var bezel: Bezel {
    switch screenshotFormat.platform {
        case .iPad:
            return .iPad11Pro()
        default:
            return .iPhone14Plus(.starlight)
    }
}

private var bezelScale: CGFloat {
    switch screenshotFormat.displaySize {
        case .iPhone_5_5:
            return 0.75
        case .iPhone_6_5:
            return 0.9
        case .iPad_12_9:
            return 1.05
        default:
            return 1
    }
}
```

All required formats have static helpers, eg:
* `ScreenshotFormat.iPhone_5_5` for the display size `iPhone_5_5` in portrait
* `ScreenshotFormat.iPhone_5_5(.landscape)` for the display size `iPhone_5_5` in landscape

## Environment Keys

There are two Environment values that are passed down from the previewers and the templates:
* `@Environment(\.isAspirinShot)` returns a `Bool`. Use it to let your views know that they are being featured in a screenshot, which can be used to adjust what is being displayed (eg replace a video player with a static image)
* `@Environment(\.screenshotFormat)` returns a `ScreenshotFormat`. Use it in your screenshot views to adjust your screenshots to each `DisplaySize`.

## Screenshot Templates

(🚧 WIP - use the starter kit folder)

You can start from scratch, but using these views will do 3 things for you:
* resize the content depending on the environment `screenshotFormat`
* set `isAspirinShot` to `true` (so that it's enabled if you use custom previewers)
* handle the background to make sure it's never transparent in your PNGs

* `ScreenshotView`: bare minimum, see comments in docs
* `ScreenshotWithTitleView`: just adds a title on top or below your screenshot. Customize it with `ScreenshotViewConfiguration`.

## Bezels (views wrappers that may or may not look like a device)

(🚧 WIP - use the starter kit folder)

* `MinimalBezelModifier` / `.minimalBezel()` and `MinimalBezelConfiguration`
* `ProductBezelModifier` / `.productBezel()` and `ProductBezelConfiguration`
* `StatusBarView` and `StatusBarConfiguration`
* `BottomBarView` and `BottomBarConfiguration`

You can give the status bar any color you want when using a frame. For instance, this is a way to get the default color for a visible toolbar in an Navigation view:
```swift
.productBezel(statusBar: .black(on: Color(red: 0.973, green: 0.973, blue: 0.973, opacity: 1.0)))
```
You can look at the doc of `StatusBarView` and `StatusBarConfiguration` for more presets and infos.

## Text Helpers

(🚧 WIP - use the starter kit folder)

* `AutoResizableText`
* `ColoredEmphasisText`
* `AttributedString.colorEmphasis`
* `AttributedString(envLocalized)`
* `NSLocalizedString(envLocalized)`

## Backgrounds

(🚧 WIP - use the starter kit folder)

Aside from plain colors and gradients, have fun with:
* `SFPatternView`

## Widgets

(🚧 WIP - use the starter kit folder)

* `HomeScreenView`

At the moment, you'll need to add your widget views to your app's target, or to a dedicated target that doesn't require a `WidgetPreviewContext`. I am investigating other solutions.

# Adjusting layouts for each display size

If you want to tweak your design more precisely, these modifiers that take a dictionary of screenshot formats and values will help:

* `.fontShot()`
* `.paddingShot()`
* `.scaleEffectShot()`
* `.offsetShot()`

Here's how you'd use `.scaleEffectShot` instead of `.scaleEffect` to have a different scale ratio based on the display size.
```swift
.scaleEffectShot([
    .iPhone_5_5: 1, // Could be omitted, 1 is the default
    .iPhone_6_5: 1.5,
    .iPad_12_9: 2
])
```

You could do without that and use `@Environment(\.screenshotFormat)` and computed attributes in your designs, but I find it easier to design the screenshots that way. Make sure you use `ScreenshotPreviewsBoard` in your `PreviewProvider` to compare each designs next to each other.