1. rename some methods in `qx.html.Element` (because it's different from base class one)
    * addListener
    * hasListener
    * removeListener
2. delete all BaseArray methods
3. `qx.ui.table.cellrenderer.Abstract` change method signature  
    from "override def createDataCellHtml(cellInfo: js.Any, htmlArr: js.Array[**String**]): Boolean = js.native"  
    to "override def createDataCellHtml(cellInfo: js.Any, htmlArr: js.Array[**java.lang.String**]): Boolean = js.native"