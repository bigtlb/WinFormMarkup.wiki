# TableLocation
```csharp
public class TableLocation
```

## Summary



## Members

* [.ctor](#.ctor)
* [.ctor](#.ctor)
* [Column](#Column)
* [ColumnSpan](#ColumnSpan)
* [Control](#Control)
* [HasSpans](#HasSpans)
* [Row](#Row)
* [RowSpan](#RowSpan)

### .ctor

```csharp
public TableLocation(int column, int row, Control control)
```


#### See Also
* public class Control : Component
### .ctor

```csharp
public TableLocation(int column, int row, int columnSpan, int rowSpan, Control control)
```


#### See Also
* public class Control : Component
### Column

```csharp
public int Column { get; }
```


### ColumnSpan

```csharp
public int ColumnSpan { get; }
```


### Control

```csharp
public Control Control { get; }
```


#### See Also
* public class Control : Component
### HasSpans

```csharp
public bool HasSpans { get; }
```


### Row

```csharp
public int Row { get; }
```


### RowSpan

```csharp
public int RowSpan { get; }
```


