
## Methods
### Text
```csharp
Control Control.Text(string text)
```
Applies the string to the controls `Text` property, and returns a reference to the control.

### Dock
```csharp
Control Control.Dock(DockStyle dockPosition)
```
Applies the DockStyle to the `Dock` property and returns a reference to the control;

### Padding
```csharp
Padding(params int[] padding)
```
Accepts 1 _(all sides)_, 2 _(horizontal & vertical)_, or 4 _(left, top, right, bottom)_ integers, applies them to the `Padding` property, and returns a reference to the control.