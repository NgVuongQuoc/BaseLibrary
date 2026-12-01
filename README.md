# BaseLibrary

Reusable iOS base utilities and UIKit/Foundation extensions.

## BaseBottomBar

`BaseBottomBar` is a native UIKit bottom-navigation component implemented entirely
inside `BaseLibrary`. It supports regular tabs, a center action, badges, disabled
items, multiple indicator styles, optional animations, haptic feedback, content
transitions, reselect callbacks, and animated hide/show.

### Basic usage

```swift
import BaseLibrary

final class MainTabBarController: BaseBottomBarController {
    override func viewDidLoad() {
        super.viewDidLoad()

        bottomBarConfiguration = BaseBottomBarConfiguration(
            appearance: BaseBottomBarAppearance(
                backgroundStyle: .notched(notchDiameter: 64, cornerRadius: 0),
                indicatorStyle: .circle(diameter: 48),
                backgroundColor: .systemBackground,
                indicatorColor: .systemPink,
                selectedItemColor: .white,
                normalItemColor: .secondaryLabel,
                showsTitles: true
            ),
            selectionAnimation: .spring(duration: 0.45, dampingRatio: 0.72),
            hapticFeedback: .selection
        )
        contentTransition = .slide(duration: 0.25)

        setTabs([
            BaseBottomBarTab(
                viewController: HomeViewController(),
                image: UIImage(systemName: "house")!,
                selectedImage: UIImage(systemName: "house.fill"),
                title: "Home",
                accessibilityLabel: "Home"
            ),
            .action(
                image: UIImage(systemName: "plus")!,
                accessibilityLabel: "Create"
            ),
            BaseBottomBarTab(
                viewController: SettingsViewController(),
                image: UIImage(systemName: "gearshape")!,
                selectedImage: UIImage(systemName: "gearshape.fill"),
                title: "Settings",
                accessibilityLabel: "Settings"
            )
        ], selectedIndex: 0)
    }

    override func bottomBarDidTriggerAction(at index: Int) {
        present(CreateViewController(), animated: true)
    }

    override func bottomBarDidReselectTab(at index: Int) {
        // Example: scroll the current tab to the top.
    }

    override func shouldSelectTab(at index: Int) -> Bool {
        // Return false to block a tab, for example when authentication is required.
        true
    }
}
```

### Animation choices

Selection indicator animations:

```swift
bottomBarConfiguration.selectionAnimation = .none
bottomBarConfiguration.selectionAnimation = .ease(duration: 0.25)
bottomBarConfiguration.selectionAnimation = .fade(duration: 0.2)
bottomBarConfiguration.selectionAnimation = .spring(duration: 0.45, dampingRatio: 0.72)
bottomBarConfiguration.selectionAnimation = .bounce(duration: 0.4)
bottomBarConfiguration.selectionAnimation = .toss
```

Use `bounce` for a squash-and-release effect at the destination. Use `toss` when
the circle should travel upward in an arc and then land on the selected tab.

For the complete toss preset, only choose its colors and whether titles appear:

```swift
bottomBarConfiguration = .toss(
    backgroundColor: .systemYellow,
    indicatorColor: .systemBlue,
    selectedItemColor: .white,
    normalItemColor: .secondaryLabel,
    showsTitles: true
)
```

The complete preset reproduces AMTabView's original sizing, ball trajectory,
two-phase notch transition, tint timing, 60-point bar, safe-area fill, and
immediate child-controller switch. Tapping the selected item makes the ball
jump vertically and triggers `bottomBarDidReselectTab(at:)`.

Set controller-level options before or after the preset to override its
60-point height and immediate content switch:

```swift
bottomBarHeight = 72
contentTransition = .crossDissolve(duration: 0.2)
bottomBarConfiguration = .toss()
```

Content transitions:

```swift
contentTransition = .none
contentTransition = .crossDissolve(duration: 0.2)
contentTransition = .slide(duration: 0.25)
contentTransition = .scale(duration: 0.2)
```

Disable every animation:

```swift
bottomBarConfiguration.animationsEnabled = false
contentTransition = .none
```

Reduce Motion is honored automatically by default.

### Indicator and background styles

```swift
bottomBarConfiguration.appearance.indicatorStyle = .none
bottomBarConfiguration.appearance.indicatorStyle = .circle(diameter: 48)
bottomBarConfiguration.appearance.indicatorStyle = .pill(
    size: CGSize(width: 56, height: 34)
)
bottomBarConfiguration.appearance.indicatorStyle = .underline(width: 28, height: 3)

bottomBarConfiguration.appearance.backgroundStyle = .flat(cornerRadius: 0)
bottomBarConfiguration.appearance.backgroundStyle = .floating(
    horizontalInset: 16,
    cornerRadius: 24
)
bottomBarConfiguration.appearance.backgroundStyle = .notched(
    notchDiameter: 64,
    cornerRadius: 0
)
bottomBarConfiguration.appearance.backgroundStyle = .liquidGlass(
    horizontalInset: 16,
    cornerRadius: 28,
    style: .regular,
    tintColor: .systemOrange,
    isInteractive: true,
    fallback: .systemMaterial
)
```

`flat` and `notched` are bottom-attached styles: their corner radius applies to
the two top corners while the background continues through the device safe area.
Use `floating` when all four corners should be rounded with transparent space
under the bar.

`liquidGlass` automatically uses UIKit's native `UIGlassEffect` when built with
Xcode 26 and run on iOS 26. It falls back when built with an older Xcode or when
running on iOS 15–25. Available fallbacks are `.systemUltraThinMaterial`,
`.systemThinMaterial`, `.systemMaterial`, `.systemThickMaterial`, and
`.solid(UIColor)`. When Reduce Transparency is enabled on an older system, the
bar uses a solid accessible background instead of blur.

### Runtime controls

```swift
selectTab(at: 2)
setBadge("9", at: 2)
setBadge(nil, at: 2)
setTabEnabled(false, at: 2)
setBottomBarHidden(true, animated: true)
setBottomBarHidden(false, animated: true)

var updatedItem = tabs[0].item
updatedItem.title = "Dashboard"
updateTabItem(updatedItem, at: 0)
```

## Device and Duo display cases

`DeviceDisplayType` exposes `.watch`, `.iPhone`, `.iPad`, `.duoInner`,
`.duoOuter`, and `.unspecified`. The original raw values (`0`, `1`, `2`) and
the Duo display values (`4`, `5`) remain unchanged. Raw value `3` is reserved.
`allCases` lists all six values; `isDuo` includes the two Duo displays.
Use `.unspecified` when the app cannot identify the hosting display, including
when it knows the device is Duo but has not identified which display hosts the view.

The idiom initializer classifies `.phone` as `.iPhone`, `.pad` as `.iPad`, and
other idioms as `.unspecified`. It does **not** automatically identify Duo or its
inner/outer display. A regular size class is not proof of Duo, and a compact
window can be on the inner display. The `.watch` case is available for shared
configuration; this UIKit pod does not add watchOS support.

Provide the known display to each `BaseAdaptiveViewController` from the app's
scene integration, updating it whenever that controller moves to another display:

```swift
// Configure the controllers belonging to the corresponding scenes.
innerController.displayTypeOverride = .duoInner
outerController.displayTypeOverride = .duoOuter

// Hosting display not yet identified.
controller.displayTypeOverride = .unspecified

// Restore classification from the controller's current interface idiom.
controller.displayTypeOverride = nil
```

These assignments are explicit configuration, not a hardware detector. Keep
them local to the relevant controller/scene: both displays can present content
simultaneously. Hinge angle or open/closed status alone does not identify the
display hosting a particular view. The library does not map hardware model IDs
or query iOS 27.1 APIs, so this API also builds with older SDKs.

Read `context.displayType` in the adaptive callback. A display change triggers
the callback on the next layout pass even if bounds and traits stay unchanged:

```swift
override func adaptiveLayoutDidChange(_ context: AdaptiveLayoutContext) {
    switch context.displayType {
    case .watch:
        navigationItem.title = "Apple Watch"
    case .iPhone:
        navigationItem.title = "iPhone"
    case .iPad:
        navigationItem.title = "iPad"
    case .duoInner:
        navigationItem.title = "iPhone Duo — Inner display"
    case .duoOuter:
        navigationItem.title = "iPhone Duo — Outer display"
    case .unspecified:
        navigationItem.title = "Unknown display"
    }

    // Use context.layoutType and context.availableWidth to size the content.
}
```

Existing exhaustive switches over `DeviceDisplayType` must handle the new cases.
For native Duo integration, see Apple's [hinge and scene APIs](https://developer.apple.com/videos/play/tech-talks/111464/)
and [adaptive layouts](https://developer.apple.com/videos/play/tech-talks/111463/).

## Adaptive container layouts

For screens that resize, subclass `BaseAdaptiveViewController`. It observes local
bounds, safe area, size classes and Dynamic Type, skipping unchanged layout passes.
Use `context.availableWidth` when the exact width matters: a resize does not always
change the size class. For example, an existing grid screen can implement:

```swift
override func adaptiveLayoutDidChange(_ context: AdaptiveLayoutContext) {
    guard let layout = collectionView.collectionViewLayout as? UICollectionViewFlowLayout else {
        return
    }
    // Assumes collectionView fills this controller's safe area.
    let spacing: CGFloat = 12
    let width = max(0, context.availableWidth
        - layout.sectionInset.left - layout.sectionInset.right)
    let minimumWidth: CGFloat = context.preferredContentSizeCategory.isAccessibilityCategory ? 240 : 160
    let columns = max(1, min(6, floor((width + spacing) / (minimumWidth + spacing))))
    let itemWidth = max(0, (width - (columns - 1) * spacing) / columns)
    let itemSize = CGSize(width: itemWidth, height: itemWidth)
    if layout.itemSize != itemSize || layout.minimumInteritemSpacing != spacing {
        layout.minimumInteritemSpacing = spacing
        layout.itemSize = itemSize
        layout.invalidateLayout()
    }
}
```

Create views and constraints once; update only their layout in this callback.
Do not reload data or replace controllers during resizing, so selection and input
state are retained. Handle content-specific scroll anchoring in the consuming app.
UIKit's transition coordinator supplies animation timing when available. Continuous
resizing follows normal layout passes without queuing custom animations; library
layout updates suppress animation when Reduce Motion is enabled.

Existing screens must adopt this controller to receive callbacks. This does not
detect a hinge or assume model-specific folding APIs, and does not add watchOS,
tvOS or native macOS support. The pod supports iOS 15+ in Swift 5 language mode;
Swift 6 strict concurrency compatibility has not been validated.

## Install From Git

```ruby
pod 'BaseLibrary', :git => 'https://github.com/NgVuongQuoc/BaseLibrary.git', :tag => '0.4.1'
```

ProgressHUD 13.8.3 declares iOS 13.0. On Xcode 27, add this to your `Podfile`
or merge it into your existing `post_install` hook before running `pod install`.

```ruby
post_install do |installer|
  minimum_ios = Gem::Version.new('15.0')

  installer.pods_project.targets.each do |target|
    next unless target.name == 'ProgressHUD'

    target.build_configurations.each do |configuration|
      settings = configuration.build_settings
      deployment_target = settings['IPHONEOS_DEPLOYMENT_TARGET']
      if deployment_target && Gem::Version.new(deployment_target) < minimum_ios
        settings['IPHONEOS_DEPLOYMENT_TARGET'] = minimum_ios.to_s
      end
    end
  end
end
```

## Release A New Version

1. Update `s.version` in `BaseLibrary.podspec`.
2. Commit and push changes.
3. Create a matching git tag, for example:

```sh
git tag -a 0.4.1 -m 'BaseLibrary 0.4.1'
git push origin main refs/tags/0.4.1
```

Apps can then point to that tag in their `Podfile`.

## Third-Party Notices

The complete toss preset is adapted from AMTabView 0.1.2 under the MIT license.
See `THIRD_PARTY_NOTICES.md` for the required copyright and license notice.
