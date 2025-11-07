---
title: Updating editor content from source HTML
---
This document describes how users update the main editor's content by editing HTML in a source editor. The new HTML is transferred to the main editor, the display is refreshed, and the source editor window closes, allowing users to continue editing seamlessly.

# Starting the editor content update

<SwmSnippet path="/wp-includes/js/tinymce/themes/advanced/jscripts/source_editor.js" line="1">

---

In <SwmToken path="wp-includes/js/tinymce/themes/advanced/jscripts/source_editor.js" pos="1:2:2" line-data="function saveContent() {">`saveContent`</SwmToken>, we kick off the flow by grabbing the value from the HTML source textarea and passing it to <SwmToken path="wp-includes/js/tinymce/tiny_mce.js" pos="3186:0:0" line-data="TinyMCE.prototype.setContent = function(html_content) {">`TinyMCE`</SwmToken>'s <SwmToken path="wp-includes/js/tinymce/themes/advanced/jscripts/source_editor.js" pos="2:3:3" line-data="	tinyMCE.setContent(document.getElementById(&#39;htmlSource&#39;).value);">`setContent`</SwmToken> method. This hands off the raw HTML to <SwmToken path="wp-includes/js/tinymce/tiny_mce.js" pos="3186:0:0" line-data="TinyMCE.prototype.setContent = function(html_content) {">`TinyMCE`</SwmToken> so it can update the editor's content using its own logic. Next, we need to call into <SwmPath>[wp-includes/…/tinymce/tiny_mce.js](wp-includes/js/tinymce/tiny_mce.js)</SwmPath> because that's where <SwmToken path="wp-includes/js/tinymce/themes/advanced/jscripts/source_editor.js" pos="2:3:3" line-data="	tinyMCE.setContent(document.getElementById(&#39;htmlSource&#39;).value);">`setContent`</SwmToken> is actually implemented, handling the update and any necessary UI refresh.

```javascript
function saveContent() {
	tinyMCE.setContent(document.getElementById('htmlSource').value);
```

---

</SwmSnippet>

## Updating editor content and refreshing UI

<SwmSnippet path="/wp-includes/js/tinymce/tiny_mce.js" line="3186">

---

<SwmToken path="wp-includes/js/tinymce/tiny_mce.js" pos="3186:4:4" line-data="TinyMCE.prototype.setContent = function(html_content) {">`setContent`</SwmToken> takes the new HTML and pushes it into the selected <SwmToken path="wp-includes/js/tinymce/tiny_mce.js" pos="3186:0:0" line-data="TinyMCE.prototype.setContent = function(html_content) {">`TinyMCE`</SwmToken> editor instance using <SwmToken path="wp-includes/js/tinymce/tiny_mce.js" pos="3188:5:5" line-data="		tinyMCE.selectedInstance.execCommand(&#39;mceSetContent&#39;, false, html_content);">`execCommand`</SwmToken>. Right after, it calls repaint to make sure the editor UI updates and doesn't leave any visual glitches. This step is needed to sync the internal state and the visible editor, especially after a content change.

```javascript
TinyMCE.prototype.setContent = function(html_content) {
	if (tinyMCE.selectedInstance) {
		tinyMCE.selectedInstance.execCommand('mceSetContent', false, html_content);
		tinyMCE.selectedInstance.repaint();
	}
};
```

---

</SwmSnippet>

<SwmSnippet path="/wp-includes/js/tinymce/tiny_mce.js" line="4129">

---

<SwmToken path="wp-includes/js/tinymce/tiny_mce.js" pos="4129:4:4" line-data="TinyMCEControl.prototype.repaint = function() {">`repaint`</SwmToken> checks if the browser is IE (but not Opera) and bails out early if so. For Mozilla, it runs a hack: hides the editor body, selects all content, collapses the selection, and shows the body again. This sequence clears out ghost resize handles that can linger after updates. The function assumes certain editor methods and DOM properties are available and working as expected.

```javascript
TinyMCEControl.prototype.repaint = function() {
	if (tinyMCE.isMSIE && !tinyMCE.isOpera)
		return;

	// Ugly mozilla hack to remove ghost resize handles
	try {
		this.getBody().style.display = 'none';
		this.getDoc().execCommand('selectall', false, null);
		this.getSel().collapseToStart();
		this.getBody().style.display = 'block';
	} catch (ex) {
		// Could I care less!!
	}
};
```

---

</SwmSnippet>

## Closing the editor window after update

<SwmSnippet path="/wp-includes/js/tinymce/themes/advanced/jscripts/source_editor.js" line="3">

---

Back in <SwmToken path="wp-includes/js/tinymce/themes/advanced/jscripts/source_editor.js" pos="1:2:2" line-data="function saveContent() {">`saveContent`</SwmToken>, after we've updated the editor content and refreshed the UI via <SwmPath>[wp-includes/…/tinymce/tiny_mce.js](wp-includes/js/tinymce/tiny_mce.js)</SwmPath>, we close the source editor window. This wraps up the flow and brings the user back to the main editor.

```javascript
	tinyMCE.closeWindow(window);
}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBV29yZFByZXNzUEhQJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="WordPressPHP"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
