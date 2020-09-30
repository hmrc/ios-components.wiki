### Text Input View


```swift
let model = Components.Molecules.TextInputView.Model("Enter text", leftViewText: nil, initialText: "Some Text", maxLength: 0))
let textInputView = Components.Molecules.TextInputView(frame: frame)
textInputView.updateUI(for: model)
```

To set a validation error message:

```swift
textInputView.set(validationError: "Validation Error")
```

To respond to changes:

```swift
textInputView.didChangeInput = {
    // do something
}

textInputView.didEndInput = {
    // do something
}

textInputView.didClearInput = {
    // do something
}

nameInputView.didTapReturn = {
    // do something
}
```

To set a validation error message:

```swift
textInputView.set(validationError: "Validation Error")
```

To disable enforcement of max length:

```swift
textInputView.enforceMaxLength = false
```

***

### Currency Input View

```swift
let model = Components.Molecules.CurrencyInputView.Model(title: "Title", initialText: "InitialText", maxLength: 5))
let currencyInputView = Components.Molecules.CurrencyInputView(frame: frame)
currencyInputView.updateUI(for: model)
```


***

### H4 Title Body View

```swift
let view = Components.Molecules.H4TitleBodyView(title: "Title", body: "Body")
```

***

### H5 Title Body View

```swift
let view = Components.Molecules.H5TitleBodyView(title: "Title", body: "Body")
```

***

### Bold Title Body View

```swift
let view = Components.Molecules.BoldTitleBodyView(title: "Title", body: "Body")
```

***

### Inset View

```swift
let view = Components.Molecules.InsetView(text: "Inset Text") // text can also be NSAttributedString
```

***

### Multi Column Row View

This component can display a row with one, two or three equally distributed columns. Using the optional attributes array it is possible to individually apply styling, hugging layout priority and the ability to copy the column text

```swift
let view = Components.Molecules.MultiColumnRowView(
    labels: ["Text 1", "Text 2", "Text 3"],
    style: .body
)
```
```swift    
let view = Components.Molecules.MultiColumnRowView(
    labels: ["Text 1", "Text 2"],
    attributes: [
        LabelColumn(style: .body, canCopy: false, huggingPriority: .required),
        LabelColumn(style: .bold, canCopy: true, huggingPriority: .defaultHigh)
    ]
)
```

***
### Switch Row View

```swift
let view = Components.Molecules.SwitchRowView(
    model: .init(
        title: "Title",
        body: "Body. Switch: off", // optional
        isOn: false
    )
)
view.valueChanged = { isOn in
    print("Switch is: " + isOn ? "on" : "off")
}
return view
```

***
### Icon Button View

```swift
let view = Components.Molecules.IconButtonView(
    title: "Title",
    icon: UIImage(named: "icon")
)
view.didTapButton = { _ in
    // do something
}
```

***
### Status View

```swift
let view = Components.Molecules.StatusView(
    model: .init(
        icon: UIImage(named: "icon"),
        title: "Title",
        body: "Body", // body can also be NSAttributedString
    )
)
```

***
### Warning View

```swift
let view = Components.Molecules.WarningView(
    model: .init(
        text: "Warning Text"
    )
)
```

***
### Tab Bar View
A segmented control like controller - takes an array of `Segments` and a `theme`, each segment has a closure action which is performed on item tab.
Has an optional parameter `startsSelected` which defaults to false.

#### Accessibility
Uses default button accessibility traits with a label of "segment_title, position_of_segment of number_of_segments"

#### Example Usage
```swift
let tabBarView = Components.Molecules.TabBarView(
    model: .init(
        segments: [
            .init(title: "title 1", startsSelected: true) { },
            .init(title: "title 2") { },
        ],
        theme: .dark / .light
    )
)
```

***
### Select Row View
Adds a radio button type component

#### Accessibility
Reads 'Selected / Not selected, body_text, radio button' for VO

#### Example usage
```swift
let selectRowView = Components.Molecules.SelectRowView(
    model: .init(
        isSelected: true, (defaults to false)
        body: "body text",
        selectedImage: UIImage(), (defaults to nil, if nil will use tick)
        deselectedImage: UIImage() (defaults to nil, if nil will use circle)
    )
)
selectRowView.tapHandler = {  } // Not required
```

```swift
let selectRowView = Components.Molecules.SelectRowView(
    model: .init(
        rows: [
            .init(isSelected: true, body: "Option 1"),
            .init(body: "Option 2")
        ]
    )
)
selectRowView.tapHandler = {  } // Not required            
```

***
### Select Row Group View
Group an array of `Select Row View` components along with a title, subTitle and validation label

#### Example usage

```swift
let selectRowGroupView = Components.Molecules.SelectRowGroupView(
    title: "Can we collect analytics data when you use this app?",
    subTitle: "",
    rowContent: [
        .init(label: "yes", accessibilityIdentifier: "RadioButtonYes"),
        .init(label: "no", accessibilityIdentifier: "RadioButtonNo")
    ],
    selectedIndex: 0
)
```
```swift
let selectRowGroupView2 = Components.Molecules.SelectRowGroupView(
    title: "Are you moving goods?",
    subTitle: "",
    rowContent: [
        .init(label: "yes", accessibilityIdentifier: "RadioButtonYes"),
        .init(label: "no", accessibilityIdentifier: "RadioButtonNo")
    ],
    selectedIndex: nil
)
selectRowGroupView2.set(validationError: "You must select yes or no")
```