## Table of contents
* [DOM](##DOM)
  * [Structure](###Structure)
* [SOURCES](##SOURCES)

## DOM

* DOM stands for document object model.  
* The DOM is the object created by the browser to render the webpage. 
* The html received by the server is text, and it is parsed by the browser.

### Structure

* The DOM is a tree. 
* Each node in the tree presents an html element. (tag)
* When the plain text received from the server is parsed by the browser, the parser creates the tree dynamically as it is reading the text. Therefore, the structure of the tree depends on the order and structure of the HTML file.
* As with any tree, the DOM has a root. The root is called `Document`. While the HTML file has `<html> </html>` as its highest hierarchal tag, it is parsed into a child node of `Document`. 
* The root node is also the name of the entire tree object. You can reference this (in javascript) by calling the `document` object. 
```
  const paragraphs = document.querySelectorAll("p");
  // in the example above, the document object above refers to the DOM
  // the querySelectorAll() is a method of the DOM
```


## SOURCES
* [mdn](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)