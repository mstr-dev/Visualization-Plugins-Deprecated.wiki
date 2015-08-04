Highlight and filter functionality can be supported with MicroStrategy 10 or above versions. To enable Highlight and Filter on Attribute in a customized visualization, you need to inherit them in your visualization:

```javascript
mstrmojo.vi.ui.rw._HasVisSelections,
mstrmojo.vi.ui.rw.selectors._IsMultiUnitControl,
mstrmojo.vi.ui.rw.selectors._BrushesAndHighlights
```

Doing this will automatically create relative menu items in the panel like "use as filter...".

To trigger highlight/filter, you should add click event handler to the corresponding shape, and this is related to how you design your visualization.

```javascript
.on('click', function (d) {
	that.clearSelections();		//that equals "this" in function plot scope
	that.addAttributeSelection(d.selectionAttrID, d.selectionEleID, d.selectionKeyValue);
	that.endSelections();
}); 
```

Here, when we add attribute selection, we have several parameters to fit in.

```javascript
//first, you should select an attribute as selection key
selectionAttributeName = DI.getRowTitles()/*.at(j)  jth attribute*/
header = DI.getRowHeader(i/*ith row*/).getHeader(j/*jth attribute*/);
//d.selectionAttrID is id of this attribute
d.selectionAttrID = header.t.id;
//d.selectionEleID is id of this element
d.selectionEleID = header.getElementId();
//d.selectionKeyValue is name of this attribute value
d.selectionKeyValue = header.getName();

```
After you get these information, you need one more step to integrate it into the shape item so when we click it it will find corresponding data. This can be done with D3's data function.

Once you understand your data, you can quickly add this functionality to your visualization.

The Highlight and Filter on Metric is in documentation. Pls wait for that.
