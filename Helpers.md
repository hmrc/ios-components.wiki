## Helper Methods

### String.buildStackViewFromParagraphs() -> UIStackView

A string extension method which, ideally, takes a multiline string and returns a `UIStackView` containing a mixture of `UILabel` and `Components.Atoms.BulletLabelView`. 

This is beneficial for VoiceOver as each paragraph is selected and read out individually instead of one large block.

Default `UIStackView` properties:
```swift
axis = .vertical
spacing = .spacer8
```

***
## Helper Views

### Icon Button With Disclosure
- A tappable component that has:
    - An optional leading icon with customisable tint color
    - Title text with customisable tint color
    - A chevron discolure icon with customisable tint color
    - Customisable insets
    - Customisable selected background color
```swift
let buttonWithDisclosure = IconButtonWithDisclosure(
    model: .init(
        title: "Title",
        icon: UIImage(named: "icon"),
        textColor: UIColor.black,
        iconColor: UIColor.blue,
        disclosureColor: UIColor.darkGrey,
        customSelectedStateColor: UIColor.white,
        buttonContentInsets: .init(padding: 4.0)
    )
)
```