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
* [AutoSizeChanged](#AutoSizeChanged)
* [BackColor](#BackColor)
* [BackColorChanged](#BackColorChanged)
* [BackgroundImage](#BackgroundImage)
* [BackgroundImageChanged](#BackgroundImageChanged)
* [BackgroundImageLayout](#BackgroundImageLayout)
* [BackgroundImageLayoutChanged](#BackgroundImageLayoutChanged)
* [Binding](#Binding)
* [Binding](#Binding)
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
* [DragOver](#DragOver)
* [Enabled](#Enabled)
* [EnabledChanged](#EnabledChanged)
* [Entered](#Entered)
* [Font](#Font)
* [FontChanged](#FontChanged)
* [ForeColor](#ForeColor)
* [ForeColorChanged](#ForeColorChanged)
* [GiveFeedback](#GiveFeedback)
* [GotFocus](#GotFocus)
* [HandleCreated](#HandleCreated)
* [HandleDestroyed](#HandleDestroyed)
* [Height](#Height)
* [HelpRequested](#HelpRequested)
* [ImeMode](#ImeMode)
* [ImeModeChanged](#ImeModeChanged)
* [Invalidated](#Invalidated)
* [IsAccessible](#IsAccessible)
* [KeyDown](#KeyDown)
* [KeyPress](#KeyPress)
* [KeyUp](#KeyUp)
* [Layout](#Layout)
* [Leave](#Leave)
* [Left](#Left)
* [Location](#Location)
* [Location](#Location)
* [LocationChanged](#LocationChanged)
* [LostFocus](#LostFocus)
* [Margin](#Margin)
* [MarginChanged](#MarginChanged)
* [MaximumSize](#MaximumSize)
* [MinimumSize](#MinimumSize)
* [MouseCaptureChanged](#MouseCaptureChanged)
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
* [PaddingChanged](#PaddingChanged)
* [Paint](#Paint)
* [Parent](#Parent)
* [ParentChanged](#ParentChanged)
* [PreviewKeyDown](#PreviewKeyDown)
* [QueryAccessibilityHelp](#QueryAccessibilityHelp)
* [QueryContinueDrag](#QueryContinueDrag)
* [Region](#Region)
* [RegionChanged](#RegionChanged)
* [Resize](#Resize)
* [RightToLeft](#RightToLeft)
* [RightToLeftChanged](#RightToLeftChanged)
* [Site](#Site)
* [Size](#Size)
* [SizeChanged](#SizeChanged)
* [StyleChanged](#StyleChanged)
* [SystemColorsChanged](#SystemColorsChanged)
* [TabIndex](#TabIndex)
* [TabIndexChanged](#TabIndexChanged)
* [TabStop](#TabStop)
* [TabStopChanged](#TabStopChanged)
* [Tag](#Tag)
* [Text](#Text)
* [TextChanged](#TextChanged)
* [ToBack](#ToBack)
* [ToFront](#ToFront)
* [Top](#Top)
* [UseWaitCursor](#UseWaitCursor)
* [Validated](#Validated)
* [Validating](#Validating)
* [Visible](#Visible)
* [VisibleChanged](#VisibleChanged)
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
### AutoSizeChanged

```csharp
public static TControl AutoSizeChanged<TControl>(this TControl control, Action<TControl> action)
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
### BackColorChanged

```csharp
public static TControl BackColorChanged<TControl>(this TControl control, Action<TControl> action)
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
### BackgroundImageChanged

```csharp
public static TControl BackgroundImageChanged<TControl>(this TControl control, 
    Action<TControl> action)
    where TControl : Control
```

Hooks the `Control.BackgroundImageChanged` event to call the provided `action`, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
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
### BackgroundImageLayoutChanged

```csharp
public static TControl BackgroundImageLayoutChanged<TControl>(this TControl control, 
    Action<TControl> action)
    where TControl : Control
```

Hooks the `Control.BackgroundImageLayoutChanged` event to call the provided `action`, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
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

    UpdateMode is OnPropertyChanged, formattingEnabled=false

#### Parameters

| Name | Summary |
:-- | :--
| control | Target of the data binding |
| source | Source of the data binding |
| sourceProp | A lambda expression accessing the source property (path derived through reflection and can be several levels deep) |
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

    UpdateMode is OnPropertyChanged, formattingEnabled=false

#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| source | Source of the data binding |
| sourceProp | A lambda expression accessing the source property (path derived through reflection and can be several levels deep) |

#### See Also
* public class Control : Component
* public class Expression : LambdaExpression
* public delegate TSourceProp Func(TSource arg);
* public class TControl : Control
* public class TSource
* public class TSourceProp
### BindingContextChanged

```csharp
public static TControl BindingContextChanged<TControl>(this TControl control, 
    Action<TControl> action)
    where TControl : Control
```

Hooks the `Control.BindingContextChanged` event to call the provided `action`, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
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
### CausesValidationChanged

```csharp
public static TControl CausesValidationChanged<TControl>(this TControl control, 
    Action<TControl> action)
    where TControl : Control
```

Hooks the `Control.CausesValidationChanged` event to call the provided `action`, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl obj);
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
### ClientSizeChanged

```csharp
public static TControl ClientSizeChanged<TControl>(this TControl control, Action<TControl> action)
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
### ContextMenuStripChanged

```csharp
public static TControl ContextMenuStripChanged<TControl>(this TControl control, 
    Action<TControl> action)
    where TControl : Control
```

Hooks the `Control.ContextMenuStripChanged` event to call the provided `action`, and returns a reference to the control.
#### Parameters

| Name | Summary |
:-- | :--
| control |  |
| action |  |

#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### ControlAdded

```csharp
public static TControl ControlAdded<TControl>(this TControl control, 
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
### ControlRemoved

```csharp
public static TControl ControlRemoved<TControl>(this TControl control, 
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
### Controls

```csharp
public static TControl Controls<TControl>(this TControl control, params Control[] children)
    where TControl : Control
```

Adds all of the `children`to the control, and return the current control.

    Any child control added with a DockStyle.Fill will be brought to front.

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
### CursorChanged

```csharp
public static TControl CursorChanged<TControl>(this TControl control, Action<TControl> action)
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
### DockChanged

```csharp
public static TControl DockChanged<TControl>(this TControl control, Action<TControl> action)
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
### DragDrop

```csharp
public static TControl DragDrop<TControl>(this TControl control, 
    Action<TControl, DragEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, DragEventArgs arg2);
* public class Control : Component
* public class DragEventArgs : EventArgs
* public class TControl : Control
### DragEnter

```csharp
public static TControl DragEnter<TControl>(this TControl control, 
    Action<TControl, DragEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, DragEventArgs arg2);
* public class Control : Component
* public class DragEventArgs : EventArgs
* public class TControl : Control
### DragLeave

```csharp
public static TControl DragLeave<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### DragOver

```csharp
public static TControl DragOver<TControl>(this TControl control, 
    Action<TControl, DragEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, DragEventArgs arg2);
* public class Control : Component
* public class DragEventArgs : EventArgs
* public class TControl : Control
### Enabled

```csharp
public static TControl Enabled<TControl>(this TControl control, bool enabled)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public class TControl : Control
### EnabledChanged

```csharp
public static TControl EnabledChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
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
### FontChanged

```csharp
public static TControl FontChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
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
### ForeColorChanged

```csharp
public static TControl ForeColorChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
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
### HandleCreated

```csharp
public static TControl HandleCreated<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### HandleDestroyed

```csharp
public static TControl HandleDestroyed<TControl>(this TControl control, Action<TControl> action)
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
### HelpRequested

```csharp
public static TControl HelpRequested<TControl>(this TControl control, 
    Action<TControl, HelpEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, HelpEventArgs arg2);
* public class Control : Component
* public class HelpEventArgs : EventArgs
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
### Invalidated

```csharp
public static TControl Invalidated<TControl>(this TControl control, 
    Action<TControl, InvalidateEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, InvalidateEventArgs arg2);
* public class Control : Component
* public class InvalidateEventArgs : EventArgs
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
### LocationChanged

```csharp
public static TControl LocationChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### LostFocus

```csharp
public static TControl LostFocus<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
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
### MarginChanged

```csharp
public static TControl MarginChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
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
### MouseCaptureChanged

```csharp
public static TControl MouseCaptureChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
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
### PaddingChanged

```csharp
public static TControl PaddingChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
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
### ParentChanged

```csharp
public static TControl ParentChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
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
### RegionChanged

```csharp
public static TControl RegionChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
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
### RightToLeftChanged

```csharp
public static TControl RightToLeftChanged<TControl>(this TControl control, Action<TControl> action)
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
### SizeChanged

```csharp
public static TControl SizeChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### StyleChanged

```csharp
public static TControl StyleChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### SystemColorsChanged

```csharp
public static TControl SystemColorsChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### TabIndex

```csharp
public static TControl TabIndex<TControl>(this TControl control, int tabIndex)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public class TControl : Control
### TabIndexChanged

```csharp
public static TControl TabIndexChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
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
### TabStopChanged

```csharp
public static TControl TabStopChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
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
### TextChanged

```csharp
public static TControl TextChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### ToBack

```csharp
public static TControl ToBack<TControl>(this TControl control)
    where TControl : Control
```

Sends the current control to the back of the parent controls collection.
If the control has already been assigned to a parent, then this method calls `SendToBack()` immediately and returns a reference to the control.
Otherwise, if hooks the `Control.ParentChanged` event, and then invokes `SendToBack()` when the parent is assigned.

    **NOTE:** Thread-safe.  Automatically unhooks from event after `ParentChanged` has fired.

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
If the control has already been assigned to a parent, then this method calls `BringToFront()` immediately and returns a reference to the control.
Otherwise, if hooks the `Control.ParentChanged` event, and then invokes `BringToFront()` when the parent is assigned.

    **NOTE:** Thread-safe.  Automatically unhooks from event after `ParentChanged` has fired.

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
### Validated

```csharp
public static TControl Validated<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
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
### VisibleChanged

```csharp
public static TControl VisibleChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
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
