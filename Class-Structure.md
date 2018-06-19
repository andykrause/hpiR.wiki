| Type | Class | Inherits | Created by | Description |
| :----- | :----- | :-----: | :-----: | :------ | 
| **Master** | | | | |
| | `hpi` | ~many | *****Index()** + others | Unified house price index object (S3 list) containing data, model and index as well as additional analytics that can be added to it.  
||||||
| **Data** | | | | |
| | `hpi_df` | `data.frame` | **dateToPeriod()** | Transaction data.frame with dates converted to relative periods |
| | `rt` | `hpi_df`, `data.frame` | **rtCreateTrans()** | Data.frame of repeat transactions with standardized field names |
| | `hed` | `hpi_df`, `data.frame` | **hedCreatTrans()** | Data.frame of transactions with some standardized field names for use in hedonic model approach |
||||||
| **Model** | | | | |
| | `hpimodel` | Multiple (ex. `lm`) | **hpiModel()** | Flexible list containing results of the particular model selected |
| | `rtmod` | Multiple (ex. `lm`) | **rtModel()** | List containing model results of repeat transaction model
| | `hedmod` | Multiple (ex. `lm`) | **hedModel()** | List containing model results of hedonic model
||||||
| **Index** | | | | |
| | `hpiindex` | ~`ts` | **modelToIndex()** | List containing index information.  `index` slot is a `ts` object |
| | `indexsmooth` | `ts` | **smoothIndex()** | smooths an index based on the order argument | 
| | `hpiblend` | `hpiindex`, `ts` | **blendIndexes()** | Blended two or more indexes | 
||||||
| **Analytical** | | | | |
| | `indexvolatility` | NONE | **calcVolatility()** | contains rolling, mean and median volatility of an index | 
| | `hpiseries` | `hpiindex`, ~`ts`| **createSeries()** | creates a series of indexes that grow in length |
| | `hpirevision` | NONE | **calcRevision()** | Calculate the period, mean and median revision |
| | `indexerrors` | `data.frame` | **calcAccuracy()**, and subordinates | Calculate the error |
||||||
| **Visualization** | | | | |
| | `indexplot` | `gg', 'ggplot' | **plot.hpiindex()** | Plotting object for an index |
| | `smoothplot` | `gg', 'ggplot' | **plot.indexsmooth()** | Plotting object for a smoothed index |
| | `blendplot` | `gg', 'ggplot' | **plot.hpiblend()** | Plotting object for a blended index |
| | `revisionplot` | `gg', 'ggplot' | **plot.hpirevision()** | Plotting object for revision statistics |
| | `seriesplot` | `gg', 'ggplot' | **plot.hpiseries()** | Plotting object for an index series |
| | `volatiltyplot` | `gg', 'ggplot' | **plot.hpiindex()** | Plotting object for an index |
| | `errorplot` | `gtable', 'gTree', 'grob', 'gDesc' | **plot.indexerrors()** | Plotting object for a error results|


