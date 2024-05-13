# Screenshots Content

To build your screenshots, you'll rely on a combination of:
* your existing Views
* data sets - probably the one you already use for your previews
* localizations strings: to create variations of your screenshots in all languages
* assets: to add images to your screenshots (for nicer backgrounds, to feature badges, etc.)

For each of your screenshots, you'll define a `Screenshot` with a name a list of output formats (display size + orientation), and a view.

```swift
// HeroScreenshotView.swift

extension Screenshot {
    static let hero = Screenshot("Hero Screenshot", for: .iOS)

    // The above is just syntactic sugar, with the default init, it would be
    static let heroToo = Screenshot(
      "Hero Screenshot",
      formats: [
        ScreenshotFormat.iPhone_5_5(.portrait),
        ScreenshotFormat.iPhone_6_5(.portrait),
        ScreenshotFormat.iPad_12_9(.portrait),
      ]
    )

    // And if you wanted to mix orientations by platform, that's an option
    static let heroMixed = Screenshot("Hero Screenshot", for: [.iPhone, .iPad(.landscape)])
}

struct HeroScreenshotView: View {
    var body: some View {
        ScreenshotView { // A wrapper that does a couple nice things
          // The design of your screenshot
          VStack {
            Text("An app you'll love!")
            ContentView() // Replace with a view in your app
              .productBezel() // Frame it
              .scale(0.7) // Scale it, add a title, make it shine!
          }
        }
        .environment(\.managedObjectContext, PersistenceController.screenshots.viewContext) // Set environment values if needed
    }
}
```

## Views

We are in the SwiftUI realm, so:
* it's about states and not results of actions: avoid views that rely on DispatchAsync to present their "final" state
* mock your data, just like you do for previews
* you can combine your views however you like (eg: use a ZStack to zoom on a component in the views you present)

### UIKit Views

You can find an example in the starter kit.

* You'll need a `UIViewControllerRepresentable` wrapper.
* Don't forget to forward AspirinShot `@Environment` values such as `.screenshotFormat` or `isAspirinShot`.
* You'll probably need to use `NSLocalizedString(envLocalized)` (see below)

## Data & EnvironmentObjects

Just as we reuse your views, AspirinShot capitalizes on the work you've already done for your previews. So just forward your data using `.environment()` (eg: a `Core Data` preview data set), `.environmentObject()` (eg: a ViewModel), etc.

You need to consider each screenshot as a view independent from your app. When previewing in the simulator or on a device, your views are hosted by your app, so they inherit its environment. But when they are turned into PNG, that environment doesn't exist.
The solution is simple though: just add `.environment` and `.environmentObject` modifiers to each screenshot view you create.

If you have many environment objects, you may want to group them into a `ViewModifier` or to use a wrapper, for instance:

```swift
struct ScreenshotEnvironment: ViewModifier {
    func body(content: Content) -> some View {
        content
            .environment(\.colorScheme, .dark)
            .environmentObject(TabStateHandler())
    }
}
```

And then for each of your screenshot:

```swift
struct HeroScreenshotView: View {
    var body: some View {
        ScreenshotView {
            // … Your screenshot content
        }
        .modifier(ScreenshotEnvironment())
    }
}
```

### Swift Data

Create a dedicated container for your screenshot

```swift
@MainActor
let firstScreenshotContainer: ModelContainer = {
    do {
        let container = try ModelContainer(for: Item.self,
                                           configurations: .init(isStoredInMemoryOnly: true))
        
        let modelContext = container.mainContext

        let item = Item(name: "One")
        modelContext.insert(item)
        
        return container
    } catch {
        fatalError("Failed to create container")
    }
}()
```

And use it in your view:

```swift
struct FirstScreenshotView: View {
    var body: some View {
        ScreenshotView {
            …
        }
        .modelContainer(firstScreenshotContainer)
    }
}
```

## 🌐 Localization

When it comes to your marketing strings (titles, etc.), you have 2 options:
* put them in `Localizable.strings` (not ideal, ends in your app build)
* put them in a dedicated `AppStore.strings` and add it to your Target's Development Assets.

Because of the way `AttributedString` and `NSLocalizedString` behaves, you'll need to swap their init for `AttributedString(envLocalized)` and `NSLocalizedString(envLocalized)` respectively when the environment variable `isAspirinShot` is `true`. Otherwise the screenshots won't be localized.

To localize your `.strings` file automatically, check out https://github.com/GWesley/auto_localize.

When localizing a UIKit view, the UIViewController will know nothing about the SwiftUI's environment as you know, so you'll have to forward the locale. It's 3 steps process:

```swift
struct HelloWorldView: UIViewControllerRepresentable {
    @Environment(\.locale) private var locale // 1. Grab the locale from the SwiftUI's environment
    func makeUIViewController(context: Context) -> ViewController {
        let controller = ViewController()
        controller.locale = locale // 2. Pass it down to the controller (or localize your texts here)
        return controller
    }
    
    func updateUIViewController(_ uiViewController: ViewController, context: Context) {
    }
    
    typealias UIViewControllerType = ViewController
}

class ViewController: UIViewController {
    
    @IBOutlet private var label: UILabel!
    var locale: Locale = .current
    
    override func viewDidLoad() {
        super.viewDidLoad()
        label.text = NSLocalizedString(envLocalized: "Hello, world!", tableName: nil, locale: locale, comment: "") // 3. Use the locale
    }
}
```

## 🏞️ Images and other Assets

If you want to add images in your screenshots, place them in an assets catalog and add it to your Target's Development Assets.