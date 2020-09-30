### Headline Card View

```swift 
let view = Components.Organisms.HeadlineCardView(
    model: .init(
        title: "Title",
        headline: "Headline",       // Can be String or NSAttributedString
        views: [] // list of child views to display below headline
    )
)
```

Padding can be removed from child views using the `removePadding(onViews:)` method.

***
### Primary Card View

```swift
let view = Components.Organisms.PrimaryCardView(
    model: .init(
        title: "Title",
        views: [] // list of child views to display below headline
    )
)
```

Padding can be removed from child views using the `removePadding(onViews:)` method.

***
### Expanding Row View

```swift
let component = Components.Organisms.ExpandingRowView(
    model: .init(
        title: "Title",
        subtitle: "Subtitle",
        icon: UIImage(named: "icon"),
        expandedView: expandedView,
        shouldAnimateExpansion: true|false // Optional: default is true
    )
)
```

***
### Status Card View

```swift
let view = Components.StatusCardView(
    model: .init(
        icon: UIImage(named: "icon"),
        title: "Title",
        body: "Body" // body can also be NSAttributedString,
        buttonModel: .init(
            title: "Button Title", 
            actionBlock: { _ in
                handler()
            }),
        views: [UIView(), UIButton()],
        journeyId: "121212-343434-565656-787878"
    )
)
```

***
### Status Button Card View

```swift
let buttonDescriptor = ButtonDescriptor(
    style: .primary(true),
    visible: true,
    title: "Button",
    alignment: .center
)
let view = Components.StatusButtonCardView(
    model: .init(
        icon: UIImage(named: "icon"),
        title: "Title",
        body: "Body", // body can also be NSAttributedString
        buttonDescriptor: buttonDescriptor
    )
)
view.didTapButton = { _ in
    // do something
}
```

***
### Icon Button Card View

```swift
let view = Components.Organisms.IconButtonCardView(
    model: .init(
        title: "Title",
        icon: UIImage(named: "icon")
    )
)
view.didTapButton = { _ in
    // do something
}
```

***
### Information Message Card
- Headline takes an optional CTA array. If this is not nil then `BodyContent` is NOT rendered. 
If this is nil then `BodyContent` is rendered below the main `InformationMessge`

```swift
Components.Organisms.InformationMessageCard(
    model: .init(
            id: "",
            theme: .info,
            icon: UIImage(named: "warning")!,
            headline: .init(
                title: "Placeholder",
                ctas: [ .init(
                    message: "CTA Message",
                    link: "",
                    accessibilityIdentifier: "",
                    linkType: .normal,
                    displayType: .primary
                )]
            ),
            bodyContent: nil
        )
    )
```

***
### Summary Row View
- A tappable component that can display a vertical stack of Multi Column Row Views.
- Has an optional icon property that appears on the leading side of the view.

If the component is used in a list of similar items (e.g. news articles) it is possible to suffix the accessibilityLabel with the item row index and count using the `suffixAccessibilityLabel` method.

#### Accessibility
Exposes `readerTrait` property that changes the way the component interacts with the screen reader.

- `info` - Specifies that the row will be read out element by element when read by screen reader. This is the default trait.

- `simple` - Specifies that the row will be read out as one element by screen reader.

#### Example usage

```swift
let model = Components.Organisms.SummaryRowView.Model(
    title: "Title",
    rowViews: [
        Components.Molecules.MultiColumnRowView(labels: ["Text 1", "Text 2", "Text 3"], style: .info)
    ]
)
//OR
let model = Components.Organisms.SummaryRowView.Model(
    title: "Title",
    rowViews: [
        Components.Molecules.MultiColumnRowView(labels: ["Text 1", "Text 2", "Text 3"], style: .info)
    ],
    icon: UIImage(named: "warning")
)

let view = Components.Organisms.SummaryRowView(model: model)
view.action = {
    // do something
}

view.suppressDisclosureView = true // completely hides disclosure view allowing row content to fill full width

view.setReader(trait: .info)
//OR
view.setReader(trait: .simple)
//OR
view.setReader(trait: .menu)

```