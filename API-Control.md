# ControlExtensions
```csharp
public static class ControlExtensions
```

## Summary
Fluent Extensions for Controls


## Members

* [AccessibleDefaultActionDescription](#AccessibleDefaultActionDescription)
* [AccessibleDescription](#AccessibleDescription)
* [AccessibleName](#AccessibleName)
* [AccessibleRole](#AccessibleRole)
* [AllowDrop](#AllowDrop)
* [Anchor](#Anchor)
* [AutoScrollOffset](#AutoScrollOffset)
* [AutoSize](#AutoSize)
* [BackColor](#BackColor)
* [BackgroundImage](#BackgroundImage)
* [BackgroundImageLayout](#BackgroundImageLayout)
* [Binding](#Binding)
* [Binding](#Binding)
* [Bounds](#Bounds)
* [Capture](#Capture)
* [CausesValidation](#CausesValidation)
* [ChangeUICues](#ChangeUICues)
* [Clicked](#Clicked)
* [ClientSize](#ClientSize)
* [ContextMenuStrip](#ContextMenuStrip)
* [Controls](#Controls)
* [Cursor](#Cursor)
* [Dock](#Dock)
* [DoubleClicked](#DoubleClicked)
* [Enabled](#Enabled)
* [Entered](#Entered)
* [Font](#Font)
* [ForeColor](#ForeColor)
* [GiveFeedback](#GiveFeedback)
* [GotFocus](#GotFocus)
* [Height](#Height)
* [ImeMode](#ImeMode)
* [ImeModeChanged](#ImeModeChanged)
* [IsAccessible](#IsAccessible)
* [KeyDown](#KeyDown)
* [KeyPress](#KeyPress)
* [KeyUp](#KeyUp)
* [Layout](#Layout)
* [Leave](#Leave)
* [Left](#Left)
* [Location](#Location)
* [Location](#Location)
* [Margin](#Margin)
* [MaximumSize](#MaximumSize)
* [MinimumSize](#MinimumSize)
* [MouseClicked](#MouseClicked)
* [MouseDoubleClicked](#MouseDoubleClicked)
* [MouseDown](#MouseDown)
* [MouseEnter](#MouseEnter)
* [MouseHover](#MouseHover)
* [MouseLeave](#MouseLeave)
* [MouseMove](#MouseMove)
* [MouseUp](#MouseUp)
* [MouseWheel](#MouseWheel)
* [Move](#Move)
* [Name](#Name)
* [Padding](#Padding)
* [Paint](#Paint)
* [Parent](#Parent)
* [PreviewKeyDown](#PreviewKeyDown)
* [QueryAccessibilityHelp](#QueryAccessibilityHelp)
* [QueryContinueDrag](#QueryContinueDrag)
* [Region](#Region)
* [Resize](#Resize)
* [RightToLeft](#RightToLeft)
* [SetAutoSizeChanged](#SetAutoSizeChanged)
* [SetBackColorChanged](#SetBackColorChanged)
* [SetBackgroundImageChanged](#SetBackgroundImageChanged)
* [SetBackgroundImageLayoutChanged](#SetBackgroundImageLayoutChanged)
* [SetBindingContextChanged](#SetBindingContextChanged)
* [SetCausesValidationChanged](#SetCausesValidationChanged)
* [SetClientSizeChanged](#SetClientSizeChanged)
* [SetContextMenuStripChanged](#SetContextMenuStripChanged)
* [SetControlAdded](#SetControlAdded)
* [SetControlRemoved](#SetControlRemoved)
* [SetCursorChanged](#SetCursorChanged)
* [SetDockChanged](#SetDockChanged)
* [SetDragDrop](#SetDragDrop)
* [SetDragEnter](#SetDragEnter)
* [SetDragLeave](#SetDragLeave)
* [SetDragOver](#SetDragOver)
* [SetEnabledChanged](#SetEnabledChanged)
* [SetFontChanged](#SetFontChanged)
* [SetForeColorChanged](#SetForeColorChanged)
* [SetHandleCreated](#SetHandleCreated)
* [SetHandleDestroyed](#SetHandleDestroyed)
* [SetHelpRequested](#SetHelpRequested)
* [SetInvalidated](#SetInvalidated)
* [SetLocationChanged](#SetLocationChanged)
* [SetLostFocus](#SetLostFocus)
* [SetMarginChanged](#SetMarginChanged)
* [SetMouseCaptureChanged](#SetMouseCaptureChanged)
* [SetPaddingChanged](#SetPaddingChanged)
* [SetParentChanged](#SetParentChanged)
* [SetRegionChanged](#SetRegionChanged)
* [SetRightToLeftChanged](#SetRightToLeftChanged)
* [SetSizeChanged](#SetSizeChanged)
* [SetStyleChanged](#SetStyleChanged)
* [SetSystemColorsChanged](#SetSystemColorsChanged)
* [SetTabIndexChanged](#SetTabIndexChanged)
* [SetTabStopChanged](#SetTabStopChanged)
* [SetTextChanged](#SetTextChanged)
* [SetValidated](#SetValidated)
* [SetVisibleChanged](#SetVisibleChanged)
* [Site](#Site)
* [Size](#Size)
* [TabIndex](#TabIndex)
* [TabStop](#TabStop)
* [Tag](#Tag)
* [Text](#Text)
* [ToBack](#ToBack)
* [ToFront](#ToFront)
* [Top](#Top)
* [UseWaitCursor](#UseWaitCursor)
* [Validating](#Validating)
* [Visible](#Visible)
* [Width](#Width)
* [WindowTarget](#WindowTarget)

### AccessibleDefaultActionDescription

```csharp
public static TControl AccessibleDefaultActionDescription<TControl>(this TControl control, 
    string defaultActionDescription)
    where TControl : Control
```

Sets the `Control.AccessibleDefaultActionDescription` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| defaultActionDescription |  |

#### See Also
* public class Control : Component
* public class TControl : Control
### AccessibleDescription

```csharp
public static TControl AccessibleDescription<TControl>(this TControl control, 
    string accessibleDescription)
    where TControl : Control
```

Sets the `Control.AccessibleDescription` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| accessibleDescription |  |

#### See Also
* public class Control : Component
* public class TControl : Control
### AccessibleName

```csharp
public static TControl AccessibleName<TControl>(this TControl control, string accessibleName)
    where TControl : Control
```

Sets the `Control.AccessibleName` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| accessibleName |  |

#### See Also
* public class Control : Component
* public class TControl : Control
### AccessibleRole

```csharp
public static TControl AccessibleRole<TControl>(this TControl control, 
    AccessibleRole accessibleRole)
    where TControl : Control
```

Sets the `Control.AccessibleRole` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| accessibleRole |  |

#### See Also
* public enum AccessibleRole
* public class Control : Component
* public class TControl : Control
### AllowDrop

```csharp
public static TControl AllowDrop<TControl>(this TControl control, bool allowDrop)
    where TControl : Control
```

Sets the `Control.AllowDrop` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| allowDrop |  |

#### See Also
* public class Control : Component
* public class TControl : Control
### Anchor

```csharp
public static TControl Anchor<TControl>(this TControl control, AnchorStyles anchors)
    where TControl : Control
```

Sets the `Control.Anchor` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| anchors |  |

#### See Also
* [Flags]
public enum AnchorStyles
* public class Control : Component
* public class TControl : Control
### AutoScrollOffset

```csharp
public static TControl AutoScrollOffset<TControl>(this TControl control, Point offset)
    where TControl : Control
```

Sets the `Control.AutoScrollOffset` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| offset |  |

#### See Also
* public class Control : Component
* public struct Point
* public class TControl : Control
### AutoSize

```csharp
public static TControl AutoSize<TControl>(this TControl control, bool autoSize)
    where TControl : Control
```

Sets the `Control.AutoSize` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| autoSize |  |

#### See Also
* public class Control : Component
* public class TControl : Control
### BackColor

```csharp
public static TControl BackColor<TControl>(this TControl control, Color color)
    where TControl : Control
```

Sets the `Control.BackColor` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| color |  |

#### See Also
* public struct Color
* public class Control : Component
* public class TControl : Control
### BackgroundImage

```csharp
public static TControl BackgroundImage<TControl>(this TControl control, Image image)
    where TControl : Control
```

Sets the `Control.BackgroundImage` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| image |  |

#### See Also
* public class Control : Component
* public abstract class Image : MarshalByRefObject
* public class TControl : Control
### BackgroundImageLayout

```csharp
public static TControl BackgroundImageLayout<TControl>(this TControl control, ImageLayout layout)
    where TControl : Control
```

Sets the `Control.BackgroundImageLayout` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| layout |  |

#### See Also
* public class Control : Component
* public enum ImageLayout
* public class TControl : Control
### Binding

```csharp
public static TControl Binding<TSource, TSourceProp, TControl, TTargetProp>(this TControl control, 
    TSource source, Expression<Func<TSource, TSourceProp>> sourceProp, 
    Expression<Func<TControl, TTargetProp>> targetProp, 
    Func<TSourceProp, TTargetProp>? convert = null, 
    Func<TTargetProp, TSourceProp>? convertBack = null)
    where TControl : Control
```

Sets up a `Binding` for a `Control.DataBindings` collection, and returns a reference to the control.

> UpdateMode is OnPropertyChanged, formattingEnabled=false

#### Parameters

| Name | Summary |
:-- | :--
| control | Target of the data binding |
| source | Source of the data binding |
| sourceProp | A lambda expression accessing the source property (path derived through reflection and can be<br>several levels deep) |
| targetProp | A lambda expression accessing the direct target property (must be a member accessor). |
| convert | If present, hooks the `Binding.Format` event. |
| convertBack | If present, hooks the `Binding.Parse` event. |

#### See Also
* public class Control : Component
* public class Expression : LambdaExpression
* public class Expression : LambdaExpression
* public delegate TSourceProp Func(TSource arg);
* public delegate TTargetProp Func(TControl arg);
* public delegate TTargetProp Func(TSourceProp arg);
* public delegate TSourceProp Func(TTargetProp arg);
* public class TControl : Control
* public class TSource
* public class TSourceProp
* public class TTargetProp
### Binding

```csharp
public static TControl Binding<TSource, TSourceProp, TControl>(this TControl control, 
    TSource source, Expression<Func<TSource, TSourceProp>> sourceProp)
    where TControl : Control
```

Sets up a `Binding` to the `Control.Text` property, and returns a reference to the control.

> UpdateMode is OnPropertyChanged, formattingEnabled=false

#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| source | Source of the data binding |
| sourceProp | A lambda expression accessing the source property (path derived through reflection and can be<br>several levels deep) |

#### See Also
* public class Control : Component
* public class Expression : LambdaExpression
* public delegate TSourceProp Func(TSource arg);
* public class TControl : Control
* public class TSource
* public class TSourceProp
### Bounds

```csharp
public static TControl Bounds<TControl>(this TControl control, params int[] bounds)
    where TControl : Control
```

Sets the `Control.Bounds` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| bounds | Either 2 values (`width`, `height`), ot 2 values (`let`, top`, `width`, `height`). |

#### See Also
* public class Control : Component
* public class TControl : Control
### Capture

```csharp
public static TControl Capture<TControl>(this TControl control, bool capture)
    where TControl : Control
```

Sets the `Control.Capture` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| capture |  |

#### See Also
* public class Control : Component
* public class TControl : Control
### CausesValidation

```csharp
public static TControl CausesValidation<TControl>(this TControl control, bool causesValidation)
    where TControl : Control
```

Sets the `Control.CausesValidation` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| causesValidation |  |

#### See Also
* public class Control : Component
* public class TControl : Control
### ChangeUICues

```csharp
public static TControl ChangeUICues<TControl>(this TControl control, 
    Action<TControl, UICuesEventArgs> action)
    where TControl : Control
```

Hooks the `Control.ChangeUICues` event to call the provided `action`, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl arg1, UICuesEventArgs arg2);
* public class Control : Component
* public class TControl : Control
* public class UICuesEventArgs : EventArgs
### Clicked

```csharp
public static TControl Clicked<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```

Hooks the `Control.Click` event to call the provided `action`, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### ClientSize

```csharp
public static TControl ClientSize<TControl>(this TControl control, Size clientSize)
    where TControl : Control
```

Sets the `Control.ClientSize` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| clientSize |  |

#### See Also
* public class Control : Component
* public struct Size
* public class TControl : Control
### ContextMenuStrip

```csharp
public static TControl ContextMenuStrip<TControl>(this TControl control, 
    ContextMenuStrip contextMenu)
    where TControl : Control
```

Sets the `Control.ContextMenuStrip` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| contextMenu |  |

#### See Also
* public class ContextMenuStrip : ToolStripDropDownMenu
* public class Control : Component
* public class TControl : Control
### Controls

```csharp
public static TControl Controls<TControl>(this TControl control, params Control[] children)
    where TControl : Control
```

Adds all of the `children`to the control, and return the current control.

> Any child control added with a DockStyle.Fill will be brought to front.

#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| children | `params` collection of controls to add. |

#### See Also
* public class Control : Component
* public class TControl : Control
### Cursor

```csharp
public static TControl Cursor<TControl>(this TControl control, Cursor cursor)
    where TControl : Control
```

Sets the `Control.Cursor` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| cursor |  |

#### See Also
* public class Control : Component
* public sealed class Cursor
* public class TControl : Control
### Dock

```csharp
public static TControl Dock<TControl>(this TControl control, DockStyle dockPosition)
    where TControl : Control
```

Sets the `Control.Dock` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| dockPosition |  |

#### See Also
* public class Control : Component
* public enum DockStyle
* public class TControl : Control
### DoubleClicked

```csharp
public static TControl DoubleClicked<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```

Hooks the `Control.DoubleClick` event to call the provided `action`, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### Enabled

```csharp
public static TControl Enabled<TControl>(this TControl control, bool enabled)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public class TControl : Control
### Entered

```csharp
public static TControl Entered<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### Font

```csharp
public static TControl Font<TControl>(this TControl control, Font font)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public sealed class Font : MarshalByRefObject
* public class TControl : Control
### ForeColor

```csharp
public static TControl ForeColor<TControl>(this TControl control, Color foreColor)
    where TControl : Control
```


#### See Also
* public struct Color
* public class Control : Component
* public class TControl : Control
### GiveFeedback

```csharp
public static TControl GiveFeedback<TControl>(this TControl control, 
    Action<TControl, GiveFeedbackEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, GiveFeedbackEventArgs arg2);
* public class Control : Component
* public class GiveFeedbackEventArgs : EventArgs
* public class TControl : Control
### GotFocus

```csharp
public static TControl GotFocus<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### Height

```csharp
public static TControl Height<TControl>(this TControl control, int height)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public class TControl : Control
### ImeMode

```csharp
public static TControl ImeMode<TControl>(this TControl control, ImeMode mode)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public enum ImeMode
* public class TControl : Control
### ImeModeChanged

```csharp
public static TControl ImeModeChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### IsAccessible

```csharp
public static TControl IsAccessible<TControl>(this TControl control, bool isAccessible)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public class TControl : Control
### KeyDown

```csharp
public static TControl KeyDown<TControl>(this TControl control, 
    Action<TControl, KeyEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, KeyEventArgs arg2);
* public class Control : Component
* public class KeyEventArgs : EventArgs
* public class TControl : Control
### KeyPress

```csharp
public static TControl KeyPress<TControl>(this TControl control, 
    Action<TControl, KeyPressEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, KeyPressEventArgs arg2);
* public class Control : Component
* public class KeyPressEventArgs : EventArgs
* public class TControl : Control
### KeyUp

```csharp
public static TControl KeyUp<TControl>(this TControl control, Action<TControl, KeyEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, KeyEventArgs arg2);
* public class Control : Component
* public class KeyEventArgs : EventArgs
* public class TControl : Control
### Layout

```csharp
public static TControl Layout<TControl>(this TControl control, 
    Action<TControl, LayoutEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, LayoutEventArgs arg2);
* public class Control : Component
* public sealed class LayoutEventArgs : EventArgs
* public class TControl : Control
### Leave

```csharp
public static TControl Leave<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### Left

```csharp
public static TControl Left<TControl>(this TControl control, int left)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public class TControl : Control
### Location

```csharp
public static TControl Location<TControl>(this TControl control, Point location)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public struct Point
* public class TControl : Control
### Location

```csharp
public static TControl Location<TControl>(this TControl control, int left, int top)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public class TControl : Control
### Margin

```csharp
public static TControl Margin<TControl>(this TControl control, params int[] margin)
    where TControl : Control
```

Sets the `Control.Margin` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| margin | Variable number of parameters 1 (all), 2 (horizontal, vertical), or 4 (left, top, right, bottom) |

#### See Also
* public class Control : Component
* public class TControl : Control
### MaximumSize

```csharp
public static TControl MaximumSize<TControl>(this TControl control, Size size)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public struct Size
* public class TControl : Control
### MinimumSize

```csharp
public static TControl MinimumSize<TControl>(this TControl control, Size size)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public struct Size
* public class TControl : Control
### MouseClicked

```csharp
public static TControl MouseClicked<TControl>(this TControl control, 
    Action<TControl, MouseEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, MouseEventArgs arg2);
* public class Control : Component
* public class MouseEventArgs : EventArgs
* public class TControl : Control
### MouseDoubleClicked

```csharp
public static TControl MouseDoubleClicked<TControl>(this TControl control, 
    Action<TControl, MouseEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, MouseEventArgs arg2);
* public class Control : Component
* public class MouseEventArgs : EventArgs
* public class TControl : Control
### MouseDown

```csharp
public static TControl MouseDown<TControl>(this TControl control, 
    Action<TControl, MouseEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, MouseEventArgs arg2);
* public class Control : Component
* public class MouseEventArgs : EventArgs
* public class TControl : Control
### MouseEnter

```csharp
public static TControl MouseEnter<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### MouseHover

```csharp
public static TControl MouseHover<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### MouseLeave

```csharp
public static TControl MouseLeave<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### MouseMove

```csharp
public static TControl MouseMove<TControl>(this TControl control, 
    Action<TControl, MouseEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, MouseEventArgs arg2);
* public class Control : Component
* public class MouseEventArgs : EventArgs
* public class TControl : Control
### MouseUp

```csharp
public static TControl MouseUp<TControl>(this TControl control, 
    Action<TControl, MouseEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, MouseEventArgs arg2);
* public class Control : Component
* public class MouseEventArgs : EventArgs
* public class TControl : Control
### MouseWheel

```csharp
public static TControl MouseWheel<TControl>(this TControl control, 
    Action<TControl, MouseEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, MouseEventArgs arg2);
* public class Control : Component
* public class MouseEventArgs : EventArgs
* public class TControl : Control
### Move

```csharp
public static TControl Move<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### Name

```csharp
public static TControl Name<TControl>(this TControl control, string name)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public class TControl : Control
### Padding

```csharp
public static TControl Padding<TControl>(this TControl control, params int[] padding)
    where TControl : Control
```

Sets the `Control.Padding` property, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| padding | Variable number of parameters 1 (all), 2 (horizontal, vertical), or 4 (left, top, right, bottom) |

#### See Also
* public class Control : Component
* public class TControl : Control
### Paint

```csharp
public static TControl Paint<TControl>(this TControl control, 
    Action<TControl, PaintEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, PaintEventArgs arg2);
* public class Control : Component
* public class PaintEventArgs : EventArgs
* public class TControl : Control
### Parent

```csharp
public static TControl Parent<TControl>(this TControl control, Control parent)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public class TControl : Control
### PreviewKeyDown

```csharp
public static TControl PreviewKeyDown<TControl>(this TControl control, 
    Action<TControl, PreviewKeyDownEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, PreviewKeyDownEventArgs arg2);
* public class Control : Component
* public class PreviewKeyDownEventArgs : EventArgs
* public class TControl : Control
### QueryAccessibilityHelp

```csharp
public static TControl QueryAccessibilityHelp<TControl>(this TControl control, 
    Action<TControl, QueryAccessibilityHelpEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, QueryAccessibilityHelpEventArgs arg2);
* public class Control : Component
* public class QueryAccessibilityHelpEventArgs : EventArgs
* public class TControl : Control
### QueryContinueDrag

```csharp
public static TControl QueryContinueDrag<TControl>(this TControl control, 
    Action<TControl, QueryContinueDragEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, QueryContinueDragEventArgs arg2);
* public class Control : Component
* public class QueryContinueDragEventArgs : EventArgs
* public class TControl : Control
### Region

```csharp
public static TControl Region<TControl>(this TControl control, Region region)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public sealed class Region : MarshalByRefObject
* public class TControl : Control
### Resize

```csharp
public static TControl Resize<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### RightToLeft

```csharp
public static TControl RightToLeft<TControl>(this TControl control, RightToLeft rtl)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public enum RightToLeft
* public class TControl : Control
### SetAutoSizeChanged

```csharp
public static TControl SetAutoSizeChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```

Hooks the `Control.AutoSizeChanged` event to call the provided `action`, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetBackColorChanged

```csharp
public static TControl SetBackColorChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```

Hooks the `Control.BackColorChanged` event to call the provided `action`, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetBackgroundImageChanged

```csharp
public static TControl SetBackgroundImageChanged<TControl>(this TControl control, 
    Action<TControl> action)
    where TControl : Control
```

Hooks the `Control.BackgroundImageChanged` event to call the provided `action`, and returns a reference to the
control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetBackgroundImageLayoutChanged

```csharp
public static TControl SetBackgroundImageLayoutChanged<TControl>(this TControl control, 
    Action<TControl> action)
    where TControl : Control
```

Hooks the `Control.BackgroundImageLayoutChanged` event to call the provided `action`, and returns a reference to
the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetBindingContextChanged

```csharp
public static TControl SetBindingContextChanged<TControl>(this TControl control, 
    Action<TControl> action)
    where TControl : Control
```

Hooks the `Control.BindingContextChanged` event to call the provided `action`, and returns a reference to the
control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetCausesValidationChanged

```csharp
public static TControl SetCausesValidationChanged<TControl>(this TControl control, 
    Action<TControl> action)
    where TControl : Control
```

Hooks the `Control.CausesValidationChanged` event to call the provided `action`, and returns a reference to the
control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetClientSizeChanged

```csharp
public static TControl SetClientSizeChanged<TControl>(this TControl control, 
    Action<TControl> action)
    where TControl : Control
```

Hooks the `Control.ClientSizeChanged` event to call the provided `action`, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetContextMenuStripChanged

```csharp
public static TControl SetContextMenuStripChanged<TControl>(this TControl control, 
    Action<TControl> action)
    where TControl : Control
```

Hooks the `Control.ContextMenuStripChanged` event to call the provided `action`, and returns a reference to the
control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetControlAdded

```csharp
public static TControl SetControlAdded<TControl>(this TControl control, 
    Action<TControl, ControlEventArgs> action)
    where TControl : Control
```

Hooks the `Control.ControlAdded` event to call the provided `action`, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl arg1, ControlEventArgs arg2);
* public class Control : Component
* public class ControlEventArgs : EventArgs
* public class TControl : Control
### SetControlRemoved

```csharp
public static TControl SetControlRemoved<TControl>(this TControl control, 
    Action<TControl, ControlEventArgs> action)
    where TControl : Control
```

Hooks the `Control.ControlRemoved` event to call the provided `action`, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl arg1, ControlEventArgs arg2);
* public class Control : Component
* public class ControlEventArgs : EventArgs
* public class TControl : Control
### SetCursorChanged

```csharp
public static TControl SetCursorChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```

Hooks the `Control.CursorChanged` event to call the provided `action`, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetDockChanged

```csharp
public static TControl SetDockChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```

Hooks the `Control.DockChanged` event to call the provided `action`, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetDragDrop

```csharp
public static TControl SetDragDrop<TControl>(this TControl control, 
    Action<TControl, DragEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, DragEventArgs arg2);
* public class Control : Component
* public class DragEventArgs : EventArgs
* public class TControl : Control
### SetDragEnter

```csharp
public static TControl SetDragEnter<TControl>(this TControl control, 
    Action<TControl, DragEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, DragEventArgs arg2);
* public class Control : Component
* public class DragEventArgs : EventArgs
* public class TControl : Control
### SetDragLeave

```csharp
public static TControl SetDragLeave<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetDragOver

```csharp
public static TControl SetDragOver<TControl>(this TControl control, 
    Action<TControl, DragEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, DragEventArgs arg2);
* public class Control : Component
* public class DragEventArgs : EventArgs
* public class TControl : Control
### SetEnabledChanged

```csharp
public static TControl SetEnabledChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetFontChanged

```csharp
public static TControl SetFontChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetForeColorChanged

```csharp
public static TControl SetForeColorChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetHandleCreated

```csharp
public static TControl SetHandleCreated<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetHandleDestroyed

```csharp
public static TControl SetHandleDestroyed<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetHelpRequested

```csharp
public static TControl SetHelpRequested<TControl>(this TControl control, 
    Action<TControl, HelpEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, HelpEventArgs arg2);
* public class Control : Component
* public class HelpEventArgs : EventArgs
* public class TControl : Control
### SetInvalidated

```csharp
public static TControl SetInvalidated<TControl>(this TControl control, 
    Action<TControl, InvalidateEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, InvalidateEventArgs arg2);
* public class Control : Component
* public class InvalidateEventArgs : EventArgs
* public class TControl : Control
### SetLocationChanged

```csharp
public static TControl SetLocationChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetLostFocus

```csharp
public static TControl SetLostFocus<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetMarginChanged

```csharp
public static TControl SetMarginChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetMouseCaptureChanged

```csharp
public static TControl SetMouseCaptureChanged<TControl>(this TControl control, 
    Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetPaddingChanged

```csharp
public static TControl SetPaddingChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetParentChanged

```csharp
public static TControl SetParentChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetRegionChanged

```csharp
public static TControl SetRegionChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetRightToLeftChanged

```csharp
public static TControl SetRightToLeftChanged<TControl>(this TControl control, 
    Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetSizeChanged

```csharp
public static TControl SetSizeChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetStyleChanged

```csharp
public static TControl SetStyleChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetSystemColorsChanged

```csharp
public static TControl SetSystemColorsChanged<TControl>(this TControl control, 
    Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetTabIndexChanged

```csharp
public static TControl SetTabIndexChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetTabStopChanged

```csharp
public static TControl SetTabStopChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetTextChanged

```csharp
public static TControl SetTextChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetValidated

```csharp
public static TControl SetValidated<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SetVisibleChanged

```csharp
public static TControl SetVisibleChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### Site

```csharp
public static TControl Site<TControl>(this TControl control, ISite site)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public interface ISite
* public class TControl : Control
### Size

```csharp
public static TControl Size<TControl>(this TControl control, Size size)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public struct Size
* public class TControl : Control
### TabIndex

```csharp
public static TControl TabIndex<TControl>(this TControl control, int tabIndex)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public class TControl : Control
### TabStop

```csharp
public static TControl TabStop<TControl>(this TControl control, bool tabStop)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public class TControl : Control
### Tag

```csharp
public static TControl Tag<TControl>(this TControl control, object tag)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public class TControl : Control
### Text

```csharp
public static TControl Text<TControl>(this TControl control, string text)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public class TControl : Control
### ToBack

```csharp
public static TControl ToBack<TControl>(this TControl control)
    where TControl : Control
```

Sends the current control to the back of the parent controls collection.
If the control has already been assigned to a parent, then this method calls `SendToBack()` immediately and returns
a reference to the control.
Otherwise, if hooks the `Control.ParentChanged` event, and then invokes `SendToBack()` when the parent is assigned.

> **NOTE:** Thread-safe.  Automatically unhooks from event after `ParentChanged` has fired.

#### Parameters

| Name | Summary |
:-- | :--
| control |  |

#### See Also
* public class Control : Component
* public class TControl : Control
### ToFront

```csharp
public static TControl ToFront<TControl>(this TControl control)
    where TControl : Control
```

Brings the current control to the front of the parent controls collection.
If the control has already been assigned to a parent, then this method calls `BringToFront()` immediately and
returns a reference to the control.
Otherwise, if hooks the `Control.ParentChanged` event, and then invokes `BringToFront()` when the parent is
assigned.

> **NOTE:** Thread-safe.  Automatically unhooks from event after `ParentChanged` has fired.

#### Parameters

| Name | Summary |
:-- | :--
| control |  |

#### See Also
* public class Control : Component
* public class TControl : Control
### Top

```csharp
public static TControl Top<TControl>(this TControl control, int top)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public class TControl : Control
### UseWaitCursor

```csharp
public static TControl UseWaitCursor<TControl>(this TControl control, bool useWait)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public class TControl : Control
### Validating

```csharp
public static TControl Validating<TControl>(this TControl control, 
    Action<TControl, CancelEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, CancelEventArgs arg2);
* public class CancelEventArgs : EventArgs
* public class Control : Component
* public class TControl : Control
### Visible

```csharp
public static TControl Visible<TControl>(this TControl control, bool visible)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public class TControl : Control
### Width

```csharp
public static TControl Width<TControl>(this TControl control, int width)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public class TControl : Control
### WindowTarget

```csharp
public static TControl WindowTarget<TControl>(this TControl control, IWindowTarget target)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public interface IWindowTarget
* public class TControl : Control
