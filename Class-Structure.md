| Class | Inherits | Created by | Description |
| :----- | :-----: | :-----: | :------ | 
| `hpi_df` | `data.frame` | **dateToPeriod()** | Transaction data.frame with dates converted to relative periods |
| `rt` | `hpi_df`, `data.frame` | **rtCreateTrans()** | Data.frame of repeat transactions with standardized field names |
| `hed` | `hpi_df`, `data.frame` | **hedCreatTrans()** | Data.frame of transactions with some standardized field names for use in hedonic model approach |
| `hpimodel` | NONE | **hpiModel()** | Flexible list containing results of the particular model selected |
| `rtmod` | NONE | **rtModel()** | List containing model results of repeat transaction model
| `hedmod` | NONE | **hedModel()** | List containing model results of hedonic model
| `hpiindex` | ~`ts` | **modelToIndex()** | List containing index information.  `index` slot is a `ts` object |
| `indexplot` | `gg', 'ggplot' | **plot.hpiindex()** | Plotting object for an index |
| `hpi` | ~many | *****Index()** + others | Unified house price index object (S3 list) containing data, model and index as well as additional analytics that can be added to it.  
| `indexvolatility` | NONE | **calcVolatility()** | contains rolling, mean and median volatility of an index | 
| `indexsmooth` | `ts` | **smoothIndex()** | smooths an index based on the order argument | 
| `hpiseries` | `hpiindex`, ~`ts`| **createSeries()** | creates a series of indexes that grow in length |
| `hpirevision` | NONE | **calcRevision()** | Calculate the period, mean and median revision |
| `indexerrors` | `data.frame` | **calcAccuracy()**, and subordinates | Calculate the error |
| `hpiblend` | `hpiindex`, `ts` | **blendIndexes()** | Blended two or more indexes | 
