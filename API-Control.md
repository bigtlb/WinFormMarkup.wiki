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
* [Also](#Also)
* [Anchor](#Anchor)
* [AutoScrollOffset](#AutoScrollOffset)
* [AutoSize](#AutoSize)
* [BackColor](#BackColor)
* [BackgroundImage](#BackgroundImage)
* [BackgroundImageLayout](#BackgroundImageLayout)
* [Bounds](#Bounds)
* [Capture](#Capture)
* [CausesValidation](#CausesValidation)
* [ClientSize](#ClientSize)
* [ContextMenuStrip](#ContextMenuStrip)
* [Controls](#Controls)
* [Cursor](#Cursor)
* [Dock](#Dock)
* [Enabled](#Enabled)
* [Font](#Font)
* [FontSize](#FontSize)
* [ForeColor](#ForeColor)
* [Height](#Height)
* [ImeMode](#ImeMode)
* [IsAccessible](#IsAccessible)
* [Leave](#Leave)
* [Left](#Left)
* [Location](#Location)
* [Location](#Location)
* [Margin](#Margin)
* [MaximumSize](#MaximumSize)
* [MaximumSize](#MaximumSize)
* [MinimumSize](#MinimumSize)
* [MinimumSize](#MinimumSize)
* [Name](#Name)
* [OnAutoSizeChanged](#OnAutoSizeChanged)
* [OnBackColorChanged](#OnBackColorChanged)
* [OnBackgroundImageChanged](#OnBackgroundImageChanged)
* [OnBackgroundImageLayoutChanged](#OnBackgroundImageLayoutChanged)
* [OnBindingContextChanged](#OnBindingContextChanged)
* [OnCausesValidationChanged](#OnCausesValidationChanged)
* [OnChangeUICues](#OnChangeUICues)
* [OnClick](#OnClick)
* [OnClientSizeChanged](#OnClientSizeChanged)
* [OnContextMenuStripChanged](#OnContextMenuStripChanged)
* [OnControlAdded](#OnControlAdded)
* [OnControlRemoved](#OnControlRemoved)
* [OnCursorChanged](#OnCursorChanged)
* [OnDockChanged](#OnDockChanged)
* [OnDoubleClick](#OnDoubleClick)
* [OnDragDrop](#OnDragDrop)
* [OnDragEnter](#OnDragEnter)
* [OnDragLeave](#OnDragLeave)
* [OnDragOver](#OnDragOver)
* [OnEnabledChanged](#OnEnabledChanged)
* [OnEnter](#OnEnter)
* [OnFontChanged](#OnFontChanged)
* [OnForeColorChanged](#OnForeColorChanged)
* [OnGiveFeedback](#OnGiveFeedback)
* [OnGotFocus](#OnGotFocus)
* [OnHandleCreated](#OnHandleCreated)
* [OnHandleDestroyed](#OnHandleDestroyed)
* [OnHelpRequested](#OnHelpRequested)
* [OnImeModeChanged](#OnImeModeChanged)
* [OnInvalidated](#OnInvalidated)
* [OnKeyDown](#OnKeyDown)
* [OnKeyPress](#OnKeyPress)
* [OnKeyUp](#OnKeyUp)
* [OnLayout](#OnLayout)
* [OnLocationChanged](#OnLocationChanged)
* [OnLostFocus](#OnLostFocus)
* [OnMarginChanged](#OnMarginChanged)
* [OnMouseCaptureChanged](#OnMouseCaptureChanged)
* [OnMouseClick](#OnMouseClick)
* [OnMouseDoubleClick](#OnMouseDoubleClick)
* [OnMouseDown](#OnMouseDown)
* [OnMouseEnter](#OnMouseEnter)
* [OnMouseHover](#OnMouseHover)
* [OnMouseLeave](#OnMouseLeave)
* [OnMouseMove](#OnMouseMove)
* [OnMouseUp](#OnMouseUp)
* [OnMouseWheel](#OnMouseWheel)
* [OnMove](#OnMove)
* [OnPaddingChanged](#OnPaddingChanged)
* [OnPaint](#OnPaint)
* [OnParentChanged](#OnParentChanged)
* [OnPreviewKeyDown](#OnPreviewKeyDown)
* [OnQueryAccessibilityHelp](#OnQueryAccessibilityHelp)
* [OnQueryContinueDrag](#OnQueryContinueDrag)
* [OnRegionChanged](#OnRegionChanged)
* [OnResize](#OnResize)
* [ONRightToLeftChanged](#ONRightToLeftChanged)
* [OnSizeChanged](#OnSizeChanged)
* [OnStyleChanged](#OnStyleChanged)
* [OnSystemColorsChanged](#OnSystemColorsChanged)
* [OnTabIndexChanged](#OnTabIndexChanged)
* [OnTabStopChanged](#OnTabStopChanged)
* [OnTextChanged](#OnTextChanged)
* [OnValidated](#OnValidated)
* [OnVisibleChanged](#OnVisibleChanged)
* [Padding](#Padding)
* [Parent](#Parent)
* [Region](#Region)
* [RightToLeft](#RightToLeft)
* [Site](#Site)
* [Size](#Size)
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
### Also

```csharp
public static TControl Also<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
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
### Enabled

```csharp
public static TControl Enabled<TControl>(this TControl control, bool enabled)
    where TControl : Control
```


#### See Also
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
### FontSize

```csharp
public static TControl FontSize<TControl>(this TControl control, int size)
    where TControl : Control
```


#### See Also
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
### IsAccessible

```csharp
public static TControl IsAccessible<TControl>(this TControl control, bool isAccessible)
    where TControl : Control
```


#### See Also
* public class Control : Component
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
### MaximumSize

```csharp
public static TControl MaximumSize<TControl>(this TControl control, int width, int height)
    where TControl : Control
```


#### See Also
* public class Control : Component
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
### MinimumSize

```csharp
public static TControl MinimumSize<TControl>(this TControl control, int width, int height)
    where TControl : Control
```


#### See Also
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
### OnAutoSizeChanged

```csharp
public static TControl OnAutoSizeChanged<TControl>(this TControl control, Action<TControl> action)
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
### OnBackColorChanged

```csharp
public static TControl OnBackColorChanged<TControl>(this TControl control, Action<TControl> action)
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
### OnBackgroundImageChanged

```csharp
public static TControl OnBackgroundImageChanged<TControl>(this TControl control, 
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
### OnBackgroundImageLayoutChanged

```csharp
public static TControl OnBackgroundImageLayoutChanged<TControl>(this TControl control, 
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
### OnBindingContextChanged

```csharp
public static TControl OnBindingContextChanged<TControl>(this TControl control, 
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
### OnCausesValidationChanged

```csharp
public static TControl OnCausesValidationChanged<TControl>(this TControl control, 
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
### OnChangeUICues

```csharp
public static TControl OnChangeUICues<TControl>(this TControl control, 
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
### OnClick

```csharp
public static TControl OnClick<TControl>(this TControl control, Action<TControl> action)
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
### OnClientSizeChanged

```csharp
public static TControl OnClientSizeChanged<TControl>(this TControl control, Action<TControl> action)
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
### OnContextMenuStripChanged

```csharp
public static TControl OnContextMenuStripChanged<TControl>(this TControl control, 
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
### OnControlAdded

```csharp
public static TControl OnControlAdded<TControl>(this TControl control, 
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
### OnControlRemoved

```csharp
public static TControl OnControlRemoved<TControl>(this TControl control, 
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
### OnCursorChanged

```csharp
public static TControl OnCursorChanged<TControl>(this TControl control, Action<TControl> action)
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
### OnDockChanged

```csharp
public static TControl OnDockChanged<TControl>(this TControl control, Action<TControl> action)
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
### OnDoubleClick

```csharp
public static TControl OnDoubleClick<TControl>(this TControl control, Action<TControl> action)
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
### OnDragDrop

```csharp
public static TControl OnDragDrop<TControl>(this TControl control, 
    Action<TControl, DragEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, DragEventArgs arg2);
* public class Control : Component
* public class DragEventArgs : EventArgs
* public class TControl : Control
### OnDragEnter

```csharp
public static TControl OnDragEnter<TControl>(this TControl control, 
    Action<TControl, DragEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, DragEventArgs arg2);
* public class Control : Component
* public class DragEventArgs : EventArgs
* public class TControl : Control
### OnDragLeave

```csharp
public static TControl OnDragLeave<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnDragOver

```csharp
public static TControl OnDragOver<TControl>(this TControl control, 
    Action<TControl, DragEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, DragEventArgs arg2);
* public class Control : Component
* public class DragEventArgs : EventArgs
* public class TControl : Control
### OnEnabledChanged

```csharp
public static TControl OnEnabledChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnEnter

```csharp
public static TControl OnEnter<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnFontChanged

```csharp
public static TControl OnFontChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnForeColorChanged

```csharp
public static TControl OnForeColorChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnGiveFeedback

```csharp
public static TControl OnGiveFeedback<TControl>(this TControl control, 
    Action<TControl, GiveFeedbackEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, GiveFeedbackEventArgs arg2);
* public class Control : Component
* public class GiveFeedbackEventArgs : EventArgs
* public class TControl : Control
### OnGotFocus

```csharp
public static TControl OnGotFocus<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnHandleCreated

```csharp
public static TControl OnHandleCreated<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnHandleDestroyed

```csharp
public static TControl OnHandleDestroyed<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnHelpRequested

```csharp
public static TControl OnHelpRequested<TControl>(this TControl control, 
    Action<TControl, HelpEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, HelpEventArgs arg2);
* public class Control : Component
* public class HelpEventArgs : EventArgs
* public class TControl : Control
### OnImeModeChanged

```csharp
public static TControl OnImeModeChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnInvalidated

```csharp
public static TControl OnInvalidated<TControl>(this TControl control, 
    Action<TControl, InvalidateEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, InvalidateEventArgs arg2);
* public class Control : Component
* public class InvalidateEventArgs : EventArgs
* public class TControl : Control
### OnKeyDown

```csharp
public static TControl OnKeyDown<TControl>(this TControl control, 
    Action<TControl, KeyEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, KeyEventArgs arg2);
* public class Control : Component
* public class KeyEventArgs : EventArgs
* public class TControl : Control
### OnKeyPress

```csharp
public static TControl OnKeyPress<TControl>(this TControl control, 
    Action<TControl, KeyPressEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, KeyPressEventArgs arg2);
* public class Control : Component
* public class KeyPressEventArgs : EventArgs
* public class TControl : Control
### OnKeyUp

```csharp
public static TControl OnKeyUp<TControl>(this TControl control, 
    Action<TControl, KeyEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, KeyEventArgs arg2);
* public class Control : Component
* public class KeyEventArgs : EventArgs
* public class TControl : Control
### OnLayout

```csharp
public static TControl OnLayout<TControl>(this TControl control, 
    Action<TControl, LayoutEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, LayoutEventArgs arg2);
* public class Control : Component
* public sealed class LayoutEventArgs : EventArgs
* public class TControl : Control
### OnLocationChanged

```csharp
public static TControl OnLocationChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnLostFocus

```csharp
public static TControl OnLostFocus<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnMarginChanged

```csharp
public static TControl OnMarginChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnMouseCaptureChanged

```csharp
public static TControl OnMouseCaptureChanged<TControl>(this TControl control, 
    Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnMouseClick

```csharp
public static TControl OnMouseClick<TControl>(this TControl control, 
    Action<TControl, MouseEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, MouseEventArgs arg2);
* public class Control : Component
* public class MouseEventArgs : EventArgs
* public class TControl : Control
### OnMouseDoubleClick

```csharp
public static TControl OnMouseDoubleClick<TControl>(this TControl control, 
    Action<TControl, MouseEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, MouseEventArgs arg2);
* public class Control : Component
* public class MouseEventArgs : EventArgs
* public class TControl : Control
### OnMouseDown

```csharp
public static TControl OnMouseDown<TControl>(this TControl control, 
    Action<TControl, MouseEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, MouseEventArgs arg2);
* public class Control : Component
* public class MouseEventArgs : EventArgs
* public class TControl : Control
### OnMouseEnter

```csharp
public static TControl OnMouseEnter<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnMouseHover

```csharp
public static TControl OnMouseHover<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnMouseLeave

```csharp
public static TControl OnMouseLeave<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnMouseMove

```csharp
public static TControl OnMouseMove<TControl>(this TControl control, 
    Action<TControl, MouseEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, MouseEventArgs arg2);
* public class Control : Component
* public class MouseEventArgs : EventArgs
* public class TControl : Control
### OnMouseUp

```csharp
public static TControl OnMouseUp<TControl>(this TControl control, 
    Action<TControl, MouseEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, MouseEventArgs arg2);
* public class Control : Component
* public class MouseEventArgs : EventArgs
* public class TControl : Control
### OnMouseWheel

```csharp
public static TControl OnMouseWheel<TControl>(this TControl control, 
    Action<TControl, MouseEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, MouseEventArgs arg2);
* public class Control : Component
* public class MouseEventArgs : EventArgs
* public class TControl : Control
### OnMove

```csharp
public static TControl OnMove<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnPaddingChanged

```csharp
public static TControl OnPaddingChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnPaint

```csharp
public static TControl OnPaint<TControl>(this TControl control, 
    Action<TControl, PaintEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, PaintEventArgs arg2);
* public class Control : Component
* public class PaintEventArgs : EventArgs
* public class TControl : Control
### OnParentChanged

```csharp
public static TControl OnParentChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnPreviewKeyDown

```csharp
public static TControl OnPreviewKeyDown<TControl>(this TControl control, 
    Action<TControl, PreviewKeyDownEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, PreviewKeyDownEventArgs arg2);
* public class Control : Component
* public class PreviewKeyDownEventArgs : EventArgs
* public class TControl : Control
### OnQueryAccessibilityHelp

```csharp
public static TControl OnQueryAccessibilityHelp<TControl>(this TControl control, 
    Action<TControl, QueryAccessibilityHelpEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, QueryAccessibilityHelpEventArgs arg2);
* public class Control : Component
* public class QueryAccessibilityHelpEventArgs : EventArgs
* public class TControl : Control
### OnQueryContinueDrag

```csharp
public static TControl OnQueryContinueDrag<TControl>(this TControl control, 
    Action<TControl, QueryContinueDragEventArgs> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl arg1, QueryContinueDragEventArgs arg2);
* public class Control : Component
* public class QueryContinueDragEventArgs : EventArgs
* public class TControl : Control
### OnRegionChanged

```csharp
public static TControl OnRegionChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnResize

```csharp
public static TControl OnResize<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### ONRightToLeftChanged

```csharp
public static TControl ONRightToLeftChanged<TControl>(this TControl control, 
    Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnSizeChanged

```csharp
public static TControl OnSizeChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnStyleChanged

```csharp
public static TControl OnStyleChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnSystemColorsChanged

```csharp
public static TControl OnSystemColorsChanged<TControl>(this TControl control, 
    Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnTabIndexChanged

```csharp
public static TControl OnTabIndexChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnTabStopChanged

```csharp
public static TControl OnTabStopChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnTextChanged

```csharp
public static TControl OnTextChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnValidated

```csharp
public static TControl OnValidated<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
* public class Control : Component
* public class TControl : Control
### OnVisibleChanged

```csharp
public static TControl OnVisibleChanged<TControl>(this TControl control, Action<TControl> action)
    where TControl : Control
```


#### See Also
* public delegate void Action(TControl obj);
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
### Parent

```csharp
public static TControl Parent<TControl>(this TControl control, Control parent)
    where TControl : Control
```


#### See Also
* public class Control : Component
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
### RightToLeft

```csharp
public static TControl RightToLeft<TControl>(this TControl control, RightToLeft rtl)
    where TControl : Control
```


#### See Also
* public class Control : Component
* public enum RightToLeft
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
### Size

```csharp
public static TControl Size<TControl>(this TControl control, int width, int height)
    where TControl : Control
```


#### See Also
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
