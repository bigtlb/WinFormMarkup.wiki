# DialogInfo
```csharp
public record DialogInfo<TDialog>
```

## Summary



## Members

* [.ctor](#.ctor)
* [Dialog](#Dialog)
* [Result](#Result)

### .ctor

```csharp
public DialogInfo(TDialog Dialog, DialogResult Result)
```


#### See Also
* public enum DialogResult
* public class TDialog
### Dialog

```csharp
public TDialog Dialog { get; set; }
```


#### See Also
* public class TDialog
### Result

```csharp
public DialogResult Result { get; set; }
```


#### See Also
* public enum DialogResult
