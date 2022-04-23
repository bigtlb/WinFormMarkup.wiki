# FormExtensions
```csharp
public static class FormExtensions
```

## Summary



## Members

* [AcceptButton](#AcceptButton)
* [AutoSize](#AutoSize)
* [CancelButton](#CancelButton)
* [Icon](#Icon)
* [MainMenuStrip](#MainMenuStrip)
* [StartPosition](#StartPosition)
* [StatusStrip](#StatusStrip)

### AcceptButton

```csharp
public static TForm AcceptButton<TForm>(this TForm form, Button acceptButton)
    where TForm : Form
```


#### See Also
* public class Button : ButtonBase
* public class Form : ContainerControl
* public class TForm : Form
### AutoSize

```csharp
public static TForm AutoSize<TForm>(this TForm form, bool autoSize, AutoSizeMode mode)
    where TForm : Form
```


#### See Also
* public enum AutoSizeMode
* public class Form : ContainerControl
* public class TForm : Form
### CancelButton

```csharp
public static TForm CancelButton<TForm>(this TForm form, Button cancelButton)
    where TForm : Form
```


#### See Also
* public class Button : ButtonBase
* public class Form : ContainerControl
* public class TForm : Form
### Icon

```csharp
public static TForm Icon<TForm>(this TForm form, Icon icon)
    where TForm : Form
```


#### See Also
* public class Form : ContainerControl
* public sealed class Icon : MarshalByRefObject
* public class TForm : Form
### MainMenuStrip

```csharp
public static TForm MainMenuStrip<TForm>(this TForm form, params ToolStripItem[] items)
    where TForm : Form
```


#### See Also
* public class Form : ContainerControl
* public class TForm : Form
* public abstract class ToolStripItem : Component
### StartPosition

```csharp
public static TForm StartPosition<TForm>(this TForm form, FormStartPosition startPosition)
    where TForm : Form
```


#### See Also
* public class Form : ContainerControl
* public enum FormStartPosition
* public class TForm : Form
### StatusStrip

```csharp
public static TForm StatusStrip<TForm>(this TForm form, params ToolStripItem[] items)
    where TForm : Form
```


#### See Also
* public class Form : ContainerControl
* public class TForm : Form
* public abstract class ToolStripItem : Component
