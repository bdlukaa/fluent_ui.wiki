The buttons avaiable for this library:

### Theming

You can use the `style` property in all the widgets below to set the style of the button.

## Button

To create a default button, you can use the `Button` widget:

```dart
Button(
  text: Text('Button'),
),
```

Which automatically produces this button:
\
<img width=150 src="https://docs.microsoft.com/en-us/windows/uwp/design/controls-and-patterns/images/controls/button.png" />

## Checkbox

To create a checkbox, you can use the `Checkbox` Widget

```dart
bool selected = false;

Checkbox(
  checked: selected,
  onChanged: (value) => setState(() => selected = value),
)
```
Reproduces this if `checked` is `false`, `true` or `null`, respectively:
\
<img width=550 src="https://docs.microsoft.com/en-us/windows/uwp/design/controls-and-patterns/images/templates-checkbox-states-default.png" />

## Toggle Switch

To create a toggle, you can use the `ToggleSwitch` widget

```dart
bool selected = false;

ToggleSwitch(
  checked: selected,
  onChanged: (value) => setState(() => selected = value),
)
```
Reproduces this if `checkes` is `true` or `false`, respectively:
\
<img width=400 src="https://docs.microsoft.com/en-us/windows/uwp/design/controls-and-patterns/images/toggleswitches01.png" />

Learn more:
  - [Choosing between ToggleSwitch and Checkbox](https://docs.microsoft.com/en-us/windows/uwp/design/controls-and-patterns/toggles#choosing-between-toggle-switch-and-check-box)

## Radio Button

To create a radio button, use the `RadioButton` Widget

```dart
int selected = 1;

Row(
  children: List.generate(3, (index) {
    return RadioButton(
      selected: selected == index,
      onChanged: (v) => setState(() => selected = index),
    );
  }),
),
```

Which produces these radio buttons:
\
<img width=550 src="https://docs.microsoft.com/en-us/windows/uwp/design/controls-and-patterns/images/radiobutton_basic.png" />

Learn more:
  - [Is this the right control for you?](https://docs.microsoft.com/en-us/windows/uwp/design/controls-and-patterns/radio-button#is-this-the-right-control)