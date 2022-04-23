# ToolStripItemExtensions
```csharp
public static class ToolStripItemExtensions
```

## Summary



## Members

* [Alignment](#Alignment)
* [Also](#Also)
* [Clicked](#Clicked)
* [Enabled](#Enabled)
* [Text](#Text)
* [TextAlign](#TextAlign)

### Alignment

```csharp
public static TToolStripItem Alignment<TToolStripItem>(this TToolStripItem item, 
    ToolStripItemAlignment textAlign)
    where TToolStripItem : ToolStripItem
```


#### See Also
* public abstract class ToolStripItem : Component
* public enum ToolStripItemAlignment
* public class TToolStripItem : ToolStripItem
### Also

```csharp
public static TToolStripItem Also<TToolStripItem>(this TToolStripItem item, 
    Action<TToolStripItem> action)
    where TToolStripItem : ToolStripItem
```


#### See Also
* public delegate void Action(TToolStripItem obj);
* public abstract class ToolStripItem : Component
* public class TToolStripItem : ToolStripItem
### Clicked

```csharp
public static TToolStripItem Clicked<TToolStripItem>(this TToolStripItem item, 
    Action<TToolStripItem> action)
    where TToolStripItem : ToolStripItem
```


#### See Also
* public delegate void Action(TToolStripItem obj);
* public abstract class ToolStripItem : Component
* public class TToolStripItem : ToolStripItem
### Enabled

```csharp
public static TToolStripItem Enabled<TToolStripItem>(this TToolStripItem item, bool enabled)
    where TToolStripItem : ToolStripItem
```


#### See Also
* public abstract class ToolStripItem : Component
* public class TToolStripItem : ToolStripItem
### Text

```csharp
public static TToolStripItem Text<TToolStripItem>(this TToolStripItem item, string text)
    where TToolStripItem : ToolStripItem
```


#### See Also
* public abstract class ToolStripItem : Component
* public class TToolStripItem : ToolStripItem
### TextAlign

```csharp
public static TToolStripItem TextAlign<TToolStripItem>(this TToolStripItem item, 
    ContentAlignment textAlign)
    where TToolStripItem : ToolStripItem
```


#### See Also
* public enum ContentAlignment
* public abstract class ToolStripItem : Component
* public class TToolStripItem : ToolStripItem
