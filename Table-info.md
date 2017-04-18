Display information about your table, ie. number of records, filtered records, record length etc. 

### Options

| Attribute         | Type           | Usage                                                                                                    |            |
|:------------------|:---------------|:---------------------------------------------------------------------------------------------------------|:-----------|
| genericTable      | table instance | used for linking table info component to table                                                           |            |
| customText        | string         | override default text provided by generic table component, useful when you want to split up the display  | (OPTIONAL) |


### Placeholders

Use placeholders in your text to display table data. Pass new text either to the table component using `gtTexts` input or to the individual table info component using `customText` input.
Ex. `Showing #recordFrom to #recordTo.` will be rendered as `Showing 1 to 10.`

**Available placeholders**

| Name               | Key                 | Description                                                                 |
|:-------------------|:--------------------|:----------------------------------------------------------------------------|
| pageCurrent        | #pageCurrent        | Displays current page number                                                |
| pageNext           | #pageNext           | Displays next page number                                                   |
| pagePrevious       | #pagePrevious       | Displays previous page number                                               |
| pageTotal          | #pageTotal          | Displays total number of pages                                              |
| recordFrom         | #recordFrom         | Displays visible record number from                                         |
| recordTo           | #recordTo           | Displays visible record number to                                           |
| recordLength       | #recordLength       | Displays number of records shown                                            |
| recordsAll         | #recordsAll         | Displays total number of records                                            |
| recordsAfterFilter | #recordsAfterFilter | Displays total number of records after filters have been applied            |
| recordsAfterSearch | #recordsAfterSearch | Displays total number of records after filters and search have been applied |

### Usage

```Html
<generic-table #myTable ...></generic-table>
<gt-table-info [genericTable]="myTable"></gt-table-info>
```
