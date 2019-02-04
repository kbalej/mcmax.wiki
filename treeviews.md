* LISTTREE page
* SELECT input
---
* Data model []{}
    * xList [< sorted table row objects>]    use ID, parentID, infoJSON.value, sequence
    * xTree { ID: { properties}},…]
        * sequence:  # in xList
        * display:  name shown in tree
        * level:  starting with 0 = top -> class
        * status: collapsed or expanded (true)  -> class
        * image: <space> + - for close and no children, can be expanded, can be collapsed
        * numberChildren: 0=end Leaf
        * show:  true /false 0
* methods
    * treeCollapse show top level only
    * treeExpand show all
    * treeClick collapse or expand depending on status
    * Drag and drop
* Css classes, none
* Html structrure, table