# FileDialogExtensions
```csharp
public static class FileDialogExtensions
```

## Summary
Fluent extensions for FileDialogs
Inherits:


## Members

* [CheckFileExists](#CheckFileExists)
* [CheckPathExists](#CheckPathExists)
* [CustomPlaces](#CustomPlaces)
* [CustomPlaces](#CustomPlaces)
* [CustomPlaces](#CustomPlaces)
* [DefaultExt](#DefaultExt)
* [FileName](#FileName)
* [Filter](#Filter)
* [InitialDirectory](#InitialDirectory)
* [OnFileOk](#OnFileOk)
* [RestoreDirectory](#RestoreDirectory)
* [ShowHelp](#ShowHelp)
* [SupportMultiDottedExtensions](#SupportMultiDottedExtensions)
* [Title](#Title)
* [ValidateNames](#ValidateNames)

### CheckFileExists

```csharp
public static TFileDialog CheckFileExists<TFileDialog>(this TFileDialog dialog, bool checkExists)
    where TFileDialog : FileDialog
```


#### See Also
* public abstract class FileDialog : CommonDialog
* public class TFileDialog : FileDialog
### CheckPathExists

```csharp
public static TFileDialog CheckPathExists<TFileDialog>(this TFileDialog dialog, bool checkExists)
    where TFileDialog : FileDialog
```


#### See Also
* public abstract class FileDialog : CommonDialog
* public class TFileDialog : FileDialog
### CustomPlaces

```csharp
public static TFileDialog CustomPlaces<TFileDialog>(this TFileDialog dialog, params string[] places)
    where TFileDialog : FileDialog
```


#### See Also
* public abstract class FileDialog : CommonDialog
* public class TFileDialog : FileDialog
### CustomPlaces

```csharp
public static TFileDialog CustomPlaces<TFileDialog>(this TFileDialog dialog, params Guid[] places)
    where TFileDialog : FileDialog
```


#### See Also
* public abstract class FileDialog : CommonDialog
* public struct Guid
* public class TFileDialog : FileDialog
### CustomPlaces

```csharp
public static TFileDialog CustomPlaces<TFileDialog>(this TFileDialog dialog, 
    params FileDialogCustomPlace[] places)
    where TFileDialog : FileDialog
```


#### See Also
* public abstract class FileDialog : CommonDialog
* public class FileDialogCustomPlace
* public class TFileDialog : FileDialog
### DefaultExt

```csharp
public static TFileDialog DefaultExt<TFileDialog>(this TFileDialog dialog, string defaultExt)
    where TFileDialog : FileDialog
```


#### See Also
* public abstract class FileDialog : CommonDialog
* public class TFileDialog : FileDialog
### FileName

```csharp
public static TFileDialog FileName<TFileDialog>(this TFileDialog dialog, string fileName)
    where TFileDialog : FileDialog
```


#### See Also
* public abstract class FileDialog : CommonDialog
* public class TFileDialog : FileDialog
### Filter

```csharp
public static TFileDialog Filter<TFileDialog>(this TFileDialog dialog, string filter)
    where TFileDialog : FileDialog
```


#### See Also
* public abstract class FileDialog : CommonDialog
* public class TFileDialog : FileDialog
### InitialDirectory

```csharp
public static TFileDialog InitialDirectory<TFileDialog>(this TFileDialog dialog, string initialPath)
    where TFileDialog : FileDialog
```


#### See Also
* public abstract class FileDialog : CommonDialog
* public class TFileDialog : FileDialog
### OnFileOk

```csharp
public static TFileDialog OnFileOk<TFileDialog>(this TFileDialog dialog, 
    Action<TFileDialog, CancelEventArgs> action)
    where TFileDialog : FileDialog
```


#### See Also
* public delegate void Action(TFileDialog arg1, CancelEventArgs arg2);
* public class CancelEventArgs : EventArgs
* public abstract class FileDialog : CommonDialog
* public class TFileDialog : FileDialog
### RestoreDirectory

```csharp
public static TFileDialog RestoreDirectory<TFileDialog>(this TFileDialog dialog, bool restore)
    where TFileDialog : FileDialog
```


#### See Also
* public abstract class FileDialog : CommonDialog
* public class TFileDialog : FileDialog
### ShowHelp

```csharp
public static TFileDialog ShowHelp<TFileDialog>(this TFileDialog dialog, bool showHelp)
    where TFileDialog : FileDialog
```


#### See Also
* public abstract class FileDialog : CommonDialog
* public class TFileDialog : FileDialog
### SupportMultiDottedExtensions

```csharp
public static TFileDialog SupportMultiDottedExtensions<TFileDialog>(this TFileDialog dialog, 
    bool multiDot)
    where TFileDialog : FileDialog
```


#### See Also
* public abstract class FileDialog : CommonDialog
* public class TFileDialog : FileDialog
### Title

```csharp
public static TFileDialog Title<TFileDialog>(this TFileDialog dialog, string title)
    where TFileDialog : FileDialog
```


#### See Also
* public abstract class FileDialog : CommonDialog
* public class TFileDialog : FileDialog
### ValidateNames

```csharp
public static TFileDialog ValidateNames<TFileDialog>(this TFileDialog dialog, bool validate)
    where TFileDialog : FileDialog
```


#### See Also
* public abstract class FileDialog : CommonDialog
* public class TFileDialog : FileDialog
