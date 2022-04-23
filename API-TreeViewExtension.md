# TreeViewExtension
```csharp
public static class TreeViewExtension
```

## Summary



## Members

* [Nodes](#Nodes)
* [SetAfterSelect](#SetAfterSelect)

### Nodes

```csharp
public static TTreeView Nodes<TTreeView>(this TTreeView treeView, params TreeNode[] nodes)
    where TTreeView : TreeView
```


#### See Also
* public class TreeNode : MarshalByRefObject
* public class TreeView : Control
* public class TTreeView : TreeView
### SetAfterSelect

```csharp
public static TTreeView SetAfterSelect<TTreeView>(this TTreeView treeView, Action<TreeNode> action)
    where TTreeView : TreeView
```


#### See Also
* public delegate void Action(TreeNode obj);
* public class TreeNode : MarshalByRefObject
* public class TreeView : Control
* public class TTreeView : TreeView
