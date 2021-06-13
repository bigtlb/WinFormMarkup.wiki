## Methods

* [ColumnStyles](#ColumnStyles)
* [RowStyles](#RowStyles)
* [TableControls](#TableControls)
* [TableLayout](#TableLayout)

### ColumnStyles
```csharp
ColumnStyles(string columnStyles)
```
Sets the `ColumnStyles` collection, and returns a reference to the panel.
>NOTE: columnStyles is a string delimited by '|' with values for each ColumnStyle.  Values are '*' or autosize, 'nn.n%' for percent width, and 'nn.n' for absolute. width

#### Examples
```csharp
var panel = new TableLayoutPanel();

panel.ColumnStyles("25|40%|40%|*");
```

### RowStyles
```csharp
RowStyles(string rowStyles)
```
Sets the `RowStyles` collection, and returns a reference to the panel.
>NOTE: rowStyles is a string delimited by '|' with values for each RowStyle.  Values are '*' or autosize, 'nn.n%' for percent height, and 'nn.n' for absolute height.

#### Examples
```csharp
var panel = new TableLayoutPanel();

panel.RowStyles("25|40%|40%|*");
```

### TableControls
```csharp
TableControls(TableLocation[] children)

public class TableLocation
{
    public TableLocation(int column, int row, Control control) : this(column, row, 1, 1, control){}
    public TableLocation(int column, int row, int columnSpan, int rowSpan, Control control){}
}
```
Sets the `Controls` collection and respective `Column`, `Row`, `ColumnSpan`, `RowSpan`, and returns a reference to the panel.

#### Examples
```csharp
var panel = new TableLayoutPanel();

panel.TableControls(
    new TableLocation(0, 0, new Label("First Name")),
    new TableLocation(1, 0, 2, 1, firstName = new TextBox()));
```

### TableLayout
```csharp
TableLayout(int columnCount, int rowCount, bool autoSize)
```
Sets the `ColumnCount`, `RowCount`, and `AutoSize` properties, and then returns a reference to the panel.

