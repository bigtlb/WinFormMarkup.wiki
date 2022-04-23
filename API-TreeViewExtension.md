# TreeViewExtension
```csharp
public static class TreeViewExtension
```

## Summary



## Members

* [Nodes](#Nodes)
* [OnAfterSelect](#OnAfterSelect)

### Nodes

```csharp
public static TTreeView Nodes<TTreeView>(this TTreeView treeView, params TreeNode[] nodes)
    where TTreeView : TreeView
```


#### See Also
* public class TreeNode : MarshalByRefObject
* public class TreeView : Control
* public class TTreeView : TreeView
### OnAfterSelect

```csharp
public static TTreeView OnAfterSelect<TTreeView>(this TTreeView treeView, Action<TreeNode> action)
    where TTreeView : TreeView
```


#### See Also
* public delegate void Action(TreeNode obj);
* public class TreeNode : MarshalByRefObject
* public class TreeView : Control
* public class TTreeView : TreeView
