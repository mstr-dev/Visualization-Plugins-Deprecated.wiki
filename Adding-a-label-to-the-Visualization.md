When we customize a D3 visualization, we may often run into circumstances when we need to add a label to describe a svg element. This label could be dropzone members or dropzone elements.

When you doing this, you should be very carefully because when we read information from dataInterface, it is HTML encoded. That means, if you directly use it as text content, you will get "\&amp;" instead of "&", not what you expected.

So if you are not very sure if your text contains characters like "& '" and so on, you may want to decode the string first, as following code suggests.

```javascript
label.text(function (d) {
	return mstrmojo.string.decodeHtmlString(d.value);
})
```
