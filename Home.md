## StatusAlert

### - Properties
```swift
var successStatus: WizardStatus
```
A struct contains the information how StatusAlert should be displayed when status is success
```swift
var warningStatus: WizardStatus
```
A struct contains the information how StatusAlert should be displayed when status is warning
```swift
var errorStatus: WizardStatus
```
A struct contains the information how StatusAlert should be displayed when status is error
```swift
var animation: WizardAnimation
```
A struct contains the information how StatusAlert should be animated
```swift
var expandable: Bool
```
Use to set up if the StatusAlert should be expanded when the message is longer than default heigh

***

## ActionAlert
### - Properties
```swift
var cornerRadius: CGFloat
```
Use to change ActionAlert's cornerRadius
```swift
var backgroundColor: UIColor
```
Use to change ActionAlert's background color
```swift
var expandable: Bool
```
Use to set up if the ActionAlert should be expanded when the message is longer than default heigh
```swift
var titleLabel: WizardLabel
```
A struct contains the information how title label should be displayed on ActionAlert
```swift
var contentLabel: WizardLabel
```
A struct contains the information how message label should be displayed on ActionAlert
```swift
var cancelButton: WizardButton
```
A struct contains the information how cancel button should be displayed on ActionAlert
```swift
var actionButton: WizardButton
```
A struct contains the information how action button should be displayed on ActionAlert
```swift
var animation: WizardAnimation
```
A struct contains the information how ActionAlert should be animated

***

## ImageActionAlert
ImageActionAlert is idendical to ActionAlert, the only difference is it comes with an image.

### - Properties
```swift
var image: UIImage
```
Use to change ImageAlert's image
```swift
var backgroundColor: UIColor
```
Use to change ImageAlert's background color
```swift
var cornerRadius: CGFloat
```
Use to change ImageAlert's cornerRadius
```swift
var expandable: Bool
```
Use to set up if the ImageActionAlert should be expanded when the message is longer than default heigh
```swift
var contentLabel: WizardLabel
```
A struct contains the information how content label should be displayed on ImageActionAlert
```swift
var actionButton: WizardButton
```
A struct contains the information how action button should be displayed on ImageActionAlert
```swift
var animation: WizardAnimation
```
A struct contains the information how ImageActionAlert should be animated

***

## TextFieldAlert
### - Properties
```swift
var backgroundColor: UIColor
```
Use to change TextFieldAlert's background color
```swift
var cornerRadius: CGFloat
```
Use to change TextFieldAlert's cornerRadius
```swift
var keyboardType: UIKeyboardType
```
Use to change TextFieldAlert's keyboard type
```swift
var expandable: Bool
```
Use to set up if the ImageActionAlert should be expanded when the message is longer than default heigh
```swift
var titleLabel: WizardLabel
```
A struct contains the information how title label should be displayed on TextFieldAlert
```swift
var textField: WizardTextField
```
A struct contains the information how text field should be displayed on TextFieldAlert
```swift
var button: WizardButton
```
A struct contains the information how confirm button should be displayed on TextFieldAlert
```swift
var animation: WizardAnimation
```
A struct contains the information how ImageActionAlert should be animated

***

## ProgressAlert
### - Properties
```swift
var cornerRadius: CGFloat
```
Use to change how ProgressAlert's cornerRadius
```swift
var backgroundColor: UIColor
```
Use to change how ProgressAlert's background color
```swift
var titleLabel: WizardLabel
```
A struct contains the information how title label should be displayed on ProgressAlert
```swift
var progressBar: WizardProgressBar
```
A struct contains the information how progress bar should be displayed on ProgressAlert

### - Functions
```swift
func showProgressAlert(viewController: UIViewController)
```
Use to show progress alert
```swift
func setProgress(progress: Float)
```
Use to update progress bar (Force to be executed in main thread)
```swift
func hideProgressAlert()
```
Use to hide progress bar (Force to be executed in main thread)

***

## Indicator
### - Properties
```swift
var color: UIColor
```
Use to change Indicator's color
```swift
var cornerRadius: CGFloat
```
Use to change Indicator's square-shape background corneradius
```swift
var backgroundColor : UIColor
```
Use to change Indicator's square-shape background color
```swift
var dimColor: UIColor
```
Use to change screen's color

### - Functions
```swift
func showIndicator(withStyle style: IndicatorStyle, viewController: UIViewController)
```
Show indicatoor with default styles (black, white)
```swift
func showIndicator(viewController: UIViewController)
```
Show Indicator with custom style
```swift
func hideIndicator()
```
Hide Indicator (Force to be executed in main thread)

***

## DatePicker
### - Properties
```swift
var backgroundColor: UIColor
```
Use to change how DatePicker's background color
```swift
var titleLabel: WizardLabel
```
A struct contains the information how title label should be displayed on DatePicker
```swift
var todayButton: WizardButton
```
A struct contains the information how today button should be displayed on DatePicker
```swift
var doneButton: WizardButton
```
A struct contains the information how done button should be displayed on DatePicker
```swift
var picker: WizardDatePicker
```
A struct contains the information how picker should be displayed on DatePicker
```swift
var animation: WizardAnimation
```
A struct contains the information how DatePicker should be animated

***

## NamePicker
### - Properties
```swift
var pickerTextColor: UIColor
```
Use to change how NamePicker's picker text color
```swift
var backgroundColor: UIColor
```
Use to change how NamePicker's background color
```swift
var titleLabel: WizardLabel
```
A struct contains the information how title label should be displayed on NamePicker
```swift
var doneButton: WizardButton
```
A struct contains the information how done button should be displayed on NamePicker
```swift
var animation: WizardAnimation
```
A struct contains the information how NamePicker should be animated