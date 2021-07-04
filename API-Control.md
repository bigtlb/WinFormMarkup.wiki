## Methods

* [AccessibleDefaultActionDescription](#AccessibleDefaultActionDescription)
* [AccessibleDescription](#AccessibleDescription)
* [AccessibleDescription](#AccessibleDescription)
* [AccessibleName](#AccessibleName)
* [AccessibleRole](#AccessibleRole)
* [AllowDrop](#AllowDrop)
* [Anchor](#Anchor)
* [AutoScrollOffset](#AutoScrollOffset)
* [AutoSize](#AutoSize)
* [AutoSizeChanged](#AutoSizeChanged)
* [BackColor](#BackColor)
* [BackColorChanged](#BackColorChanged)
* [BackgroundImage](#BackgroundImage)
* [BackgroundImageChanged](#BackgroundImageChanged)
* [BackgroundImageLayout](#BackgroundImageLayout)
* [BackgroundImageLayoutChanged](#BackgroundImageLayoutChanged)
* [Binding](#Binding)
* [Binding (default TextChanged)](#Binding-default-text)
* [BindingContextChanged](#BindingContextChanged)
* [Bounds](#Bounds)
* [Capture](#Capture)
* [CausesValidation](#CausesValidation)
* [CausesValidationChanged](#CausesValidationChanged)
* [ChangeUICues](#ChangeUICues)
* [Clicked](#Clicked)
* [ClientSize](#ClientSize)
* [ClientSizeChanged](#ClientSizeChanged)
* [ContextMenuStrip](#ContextMenuStrip)
* [ContextMenuStripChanged](#ContextMenuStripChanged)
* [ControlAdded](#ControlAdded)
* [ControlRemoved](#ControlRemoved)
* [Controls](#Controls)
* [Cursor](#Cursor)
* [CursorChanged](#CursorChanged)
* [Dock](#Dock)
* [DockChanged](#DockChanged)
* [DoubleClicked](#DoubleClicked)
* [DragDrop](#DragDrop)
* [DragEnter](#DragEnter)
* [DragLeave](#DragLeave)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Dock](#Dock)
* [Margin](#Margin)
* [Padding](#Padding)
* [Position](#Position)
* [Text](#Text)
* [ToBack](#ToBack)
* [ToFront](#ToFront)

### Anchor
```csharp
Anchor(AnchorStyles anchors)
```
Sets the `Anchor` property, and returns a reference to the control.

### AutoSize
```csharp
AutoSize(bool autoSize)
```
Sets the `AutoSize` property, and returns a reference to the control.

### BackColor
```csharp
BackColor(Color color)
```
Sets the `BackColor` property, and returns a reference to the control.

### Binding
```csharp
Binding<TSource, TSourceProp, TControl, TTargetProp>(
        TSource source, 
        Expression<Func<TSource, TSourceProp>> sourceProp, 
        Expression<Func<TControl, TTargatProp>> targetProp, 
        Func<TSourceProp, TTargetProp> convert = null, 
        Func<TTargetProp, TSourceProp> convertBack = null)
```
Sets up a `Binding` to a `Control` property, adds it to `DataBindings`, and returns a reference to the control.

> `convert` and `convertBack` may be used to convert or format from source to target and back.

### Binding (default text)
```csharp
Binding<TSource, TSourceProp, TControl, TTargetProp>(
        TSource source, 
        Expression<Func<TSource, TSourceProp>> sourceProp)
```
Sets up a `Binding` to `Control.Text` property, adds it to `DataBindings`, and returns a reference to the control.

### Bounds
```csharp
Bounds(params int[] bounds)
```
Accepts 2 _(width & height)_, or 4 _(left, top, width, height)_ integers, applies them to the `Bounds` property, and returns a reference to the control.

### Controls
```csharp
Controls(params Controls[] children)
```
Add all children to the `Controls` property, for any child controls with DockStyle.Fill the `BringToFront()` method will then be called, and then returns a reference to the control.

### Clicked
```csharp
Clicked(Action<TControl> action)
```
Attaches action to the `Click` event, and returns a reference to the control.

### Dock
```csharp
Control Control.Dock(DockStyle dockPosition)
```
Applies the DockStyle to the `Dock` property and returns a reference to the control;

### Margin
```csharp
Margin(params int[] margin)
```
Accepts 1 _(all sides)_, 2 _(horizontal & vertical)_, or 4 _(left, top, right, bottom)_ integers, applies them to the `Margin` property, and returns a reference to the control.

### Padding
```csharp
Padding(params int[] padding)
```
Accepts 1 _(all sides)_, 2 _(horizontal & vertical)_, or 4 _(left, top, right, bottom)_ integers, applies them to the `Padding` property, and returns a reference to the control.

### Position
```csharp
Position(int left, int top)
```
Sets the `Left` and `Top` properties, and returns a reference to the control.

### Text
```csharp
Control Control.Text(string text)
```
Applies the string to the controls `Text` property, and returns a reference to the control.

### ToBack
```csharp
ToBack(p)
```
If the control has already been assigned to a parent, then this method calls `SendToBack()` and returns a reference to the control.
Otherwise, registers for the ParentChanged event, and then invokes `SendToBack()` when the control is assigned to a parent.

> **NOTE:**  Thread-safe.

### ToFront
```csharp
ToFront(p)
```
If the control has already been assigned to a parent, then this method calls `BrintToFront()` and returns a reference to the control.
Otherwise, registers for the ParentChanged event, and then invokes `BringTofront()` when the control is assigned to a parent.

> **NOTE:**  Thread-safe.
