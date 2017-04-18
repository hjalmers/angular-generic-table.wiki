Display pagination for your table (uses bootstrap default markup).

**Options:**

| Attribute         | Type           | Usage                                                               |            |
|:------------------|:---------------|:--------------------------------------------------------------------|:-----------|
| genericTable      | table instance | used for linking pagination component to table                      |            |
| gtClasses         | string         | used for adding classes to pagination element, ex. pagination-sm    | (OPTIONAL) |

**Usage:**

```Html
<generic-table #myTable ...></generic-table> 
<gt-pagination [genericTable]="myTable" [gtClasses]="'pagination-sm'"></gt-pagination>
```