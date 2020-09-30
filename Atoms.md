## Atoms

### UIButton

#### Primary

  

```swift
UIButton.buildPrimaryButton(string: "Primary Button") {
	// Set other button properties by accessing $0
}
```

  

#### Disabled Primary

  

```swift
UIButton.buildPrimaryButton(string: "Disabled Primary Button", enabled: false) {
	// Set other button properties by accessing $0
}
```

  

#### Secondary

  

```swift
UIButton.buildSecondaryButton(string: "Secondary Button") {
	// Set other button properties by accessing $0
}
```

  

### UILabel
The label builder automatically set the following:
```swift
adjustsFontForContentSizeCategory = true
numberOfLines = 0
lineBreakMode = .byWordWrapping
```
They can be overridden within the closure of the label by accessing `$0`

For `H3`, `H4` and `H5` the labels are created with `accessibilityTraits = .header`
  

#### H3 

```swift
UILabel.buildH3Label {
	$0.text = "H3 Text"
}
```

#### H4

```swift
UILabel.buildH4Label {
	$0.text = "H4 Text"
}
```

  

#### H5

```swift
UILabel.buildH5Label {
	$0.text = "H5 Text"
}
```

#### Bold

```swift
UILabel.buildBoldLabel {
	$0.text = "Bold Text"
}
```

#### Body

```swift
UILabel.buildBodyLabel {
	$0.text = "Body Text"
}
```

#### Info

```swift
UILabel.buildInfoLabel {
	$0.text = "Info Text"
}
```

#### Link

```swift
UILabel.buildLinkLabel {
	$0.text = "Link Text"
}
```

#### Error

```swift
UILabel.buildErrorLabel {
	$0.text = "Error Text"
}
```

#### Bulleted

```swift
Components.Atoms.BulletLabelView(text: "bulleted text")
```

### NSMutableAttributedString
- [ ] Convert to use the new builder pattern

#### H3

```swift
NSMutableAttributedString.styled(.H3, string: "H3 Text")
```

#### H4

```swift
NSMutableAttributedString.styled(.H4, string: "H4 Text")
```

#### H5

```swift
NSMutableAttributedString.styled(.H5, string: "H5 Text")
```

#### Bold

```swift
NSMutableAttributedString.styled(.bold, string: "Bold Text")
```

#### Body

```swift
NSMutableAttributedString.styled(.body, string: "Body Text")
```

#### Info

```swift
NSMutableAttributedString.styled(.info, string: "Info Text")
```

#### Link

```swift
NSMutableAttributedString.styled(.link, string: "Link Text")
```

#### Error

```swift
NSMutableAttributedString.styled(.error, string: "Error Text")
```