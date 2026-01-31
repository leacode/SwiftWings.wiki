# SwiftWings Wiki

SwiftWings is a grab bag of pragmatic `Foundation` extensions plus focused helpers for dates, time zones, and number/string handling. This wiki expands on the README by showing how to install the library, mirror docs, and jump straight to the API notes you need.

## How to Use the Library

### Swift Package Manager (recommended)

1. In Xcode choose `File > Add Package Dependencies...`.
2. Paste `https://github.com/leacode/SwiftWings` and pick the latest version (1.9.0+ for Linux + macOS 11 support).
3. Add `SwiftWings` to every target that needs the extensions.

**Server-side**: add a dependency entry to `Package.swift`.

```swift
dependencies: [
  .package(url: "https://github.com/leacode/SwiftWings.git", from: "1.9.0")
],
targets: [
  .target(
    name: "App",
    dependencies: [.product(name: "SwiftWings", package: "SwiftWings")]
  )
]
```

### CocoaPods

```ruby
use_frameworks!

target '<Your Target>' do
  pod 'SwiftWings'
end
```

Run `pod install` and open the generated workspace.

### Carthage

```bash
brew install carthage
echo 'github "leacode/SwiftWings"' >> Cartfile
carthage update --use-xcframeworks
```

Drag the built `SwiftWings.xcframework` into your app target.

## Working with the Wiki

- The docs that live under `Docs/` in the main repo can be synced here with `Scripts/mirror_docs_to_wiki.sh`.
- Treat `SwiftWings.wiki` as a normal Git repo: edit locally, `git add/commit`, then `git push`.
- Keep screenshot assets or fixtures inside this repo so every page renders correctly.

## API Reference Index

- [Extensions Reference](Extensions) – Catalog of every namespace plus where to find its source/tests.
- [Date Utilities](DateUtilities) – Start/end-of-component math, comparisons, date ranges, and distance helpers.
- [Time-Zone Utilities](TimeZoneUtilities) – Wall-clock conversion, formatting, and DST helpers.

### Per-Namespace Notes

- [Array](extensions/Array)
- [Bundle](extensions/Bundle)
- [Codable](extensions/Codable)
- [Data & Mime Types](extensions/Data)
- [Date](extensions/Date)
- [Double](extensions/Double)
- [Int](extensions/Int)
- [Mirror](extensions/Mirror)
- [NSNumber](extensions/NSNumber)
- [NSObject](extensions/NSObject)
- [Optional](extensions/Optional)
- [Range](extensions/Range)
- [Sequence](extensions/Sequence)
- [String](extensions/String)
- [TimeZone](extensions/TimeZone)

Need something that is not listed yet? Open an issue or PR so we can expand the docs together.
