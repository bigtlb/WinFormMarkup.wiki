# SplitterControlExtension
```csharp
public static class SplitterControlExtension
```

## Summary



## Members

* [Panel1](#Panel1)
* [Panel2](#Panel2)
* [SplitterDistance](#SplitterDistance)

### Panel1

```csharp
public static TSplitContainer Panel1<TSplitContainer>(this TSplitContainer splitContainer, 
    params Control[] controls)
    where TSplitContainer : SplitContainer
```


#### See Also
* public class Control : Component
* public class SplitContainer : ContainerControl
* public class TSplitContainer : SplitContainer
### Panel2

```csharp
public static TSplitContainer Panel2<TSplitContainer>(this TSplitContainer splitContainer, 
    params Control[] controls)
    where TSplitContainer : SplitContainer
```


#### See Also
* public class Control : Component
* public class SplitContainer : ContainerControl
* public class TSplitContainer : SplitContainer
### SplitterDistance

```csharp
public static TSplitContainer SplitterDistance<TSplitContainer>(
    this TSplitContainer splitContainer, int distance)
    where TSplitContainer : SplitContainer
```


#### See Also
* public class SplitContainer : ContainerControl
* public class TSplitContainer : SplitContainer
