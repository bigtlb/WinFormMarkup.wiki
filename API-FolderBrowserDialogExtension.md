# FolderBrowserDialogExtension
```csharp
public static class FolderBrowserDialogExtension
```

## Summary



## Members

* [Description](#Description)
* [RootFolder](#RootFolder)
* [SelectedPath](#SelectedPath)
* [ShowNewFolderButton](#ShowNewFolderButton)
* [UseDescriptionForTitle](#UseDescriptionForTitle)

### Description

```csharp
public static FolderBrowserDialog Description(this FolderBrowserDialog dialog, string description)
```


#### See Also
* public sealed class FolderBrowserDialog : CommonDialog
### RootFolder

```csharp
public static FolderBrowserDialog RootFolder(this FolderBrowserDialog dialog, 
    SpecialFolder rootFolder)
```


#### See Also
* public sealed class FolderBrowserDialog : CommonDialog
* public enum SpecialFolder
### SelectedPath

```csharp
public static FolderBrowserDialog SelectedPath(this FolderBrowserDialog dialog, string selectedPath)
```


#### See Also
* public sealed class FolderBrowserDialog : CommonDialog
### ShowNewFolderButton

```csharp
public static FolderBrowserDialog ShowNewFolderButton(this FolderBrowserDialog dialog, 
    bool newFolderButton)
```


#### See Also
* public sealed class FolderBrowserDialog : CommonDialog
### UseDescriptionForTitle

```csharp
public static FolderBrowserDialog UseDescriptionForTitle(this FolderBrowserDialog dialog, 
    bool descriptionForTitle)
```


#### See Also
* public sealed class FolderBrowserDialog : CommonDialog
