# CommonDialogExtensions
```csharp
public static class CommonDialogExtensions
```

## Summary
Fluent extensions for CommonDialogs


## Members

* [OnHelpRequest](#OnHelpRequest)
* [Show](#Show)

### OnHelpRequest

```csharp
public static TCommonDialog OnHelpRequest<TCommonDialog>(this TCommonDialog dialog, 
    Action<TCommonDialog> action)
    where TCommonDialog : CommonDialog
```

Assign property in a fluent manner
#### Parameters

| Name | Summary |
:-- | :--
| dialog |  |
| action |  |

#### See Also
* public delegate void Action(TCommonDialog obj);
* public abstract class CommonDialog : Component
* public class TCommonDialog : CommonDialog
### Show

```csharp
public static DialogInfo<TCommonDialog> Show<TCommonDialog>(this TCommonDialog dialog)
    where TCommonDialog : CommonDialog
```


#### See Also
* public abstract class CommonDialog : Component
* public record DialogInfo
* public class TCommonDialog : CommonDialog
