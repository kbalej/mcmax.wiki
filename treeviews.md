* LISTTREE page
* SELECT input
---
* Data model []{}
    * xList [< sorted table row objects>]    use ID, parentID, infoJSON.value, sequence
    * xTree [ sorted <row object with node of sorted subrow objects with node… >]
    * xTree1 { ID: { properties}},…]
        * sequence:  # in xList
        * display:  name shown in tree
        * level:  starting with 0 = top -> class
        * status: collapsed or expanded (true)  -> class
        * image: <space> + - for close and no children, can be expanded, can be collapsed
        * numberChildren: 0=end Leaf
        * topLevelSequence:  # in xTree
        * class:  values for item ng-class for horizontal placement
        * show:  true /false 0
* methods
    * Ng-click on button to expand or collapse (item.ID as parameter) -> update xTree1, loop thru xTree to update parent and child node
    * Drag and drop
* Css classes, none
* Html structrure, table