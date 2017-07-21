Pass data, settings and configuration to the table and override default values using the following inputs:

| Attribute         | Type      | Usage                                                                                  |            |
|:------------------|:----------|:---------------------------------------------------------------------------------------|:-----------|
| gtSettings        | array     | used for passing settings                                                              |            |
| gtFields          | array     | used for passing field definitions                                                     |            |
| gtData            | array     | used for passing data                                                                  |            |
| gtTotals          | array     | used for passing definitions for column totals ([see configuration](https://github.com/hjalmers/angular-generic-table/wiki/configuration#user-content-totals-array)) for more info                                                              | (OPTIONAL)           |
| gtClasses         | string    | used for adding classes to table element                                               | (OPTIONAL) |
| gtTexts           | object    | use to override default texts ([see default texts](https://github.com/hjalmers/angular-generic-table/wiki/Change-texts))                                                          | (OPTIONAL) |
| gtOptions         | object    | use to override default table options ([see available options](https://github.com/hjalmers/angular-generic-table/wiki/Options))                    | (OPTIONAL) |
| gtInfo            | object    | used for passing record info to table (lazy loading only)                              | (OPTIONAL) |
| gtRowComponent    | component | used for passing expanding row component to table                                      | (OPTIONAL) |

**Usage:**
```Html
<generic-table [gtClasses]="'table-hover'" [gtSettings]="configObject.settings" [gtFields]="configObject.fields" [(gtData)]="configObject.data" [gtRowComponent]="expandedRow" [gtOptions]="{lazyLoad:true}"></generic-table>
```