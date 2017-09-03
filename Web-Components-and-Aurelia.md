In the last post in this series, we took a journey through some of the web component technologies that have been popular over the last 10 years. This post wrapped up by providing a brief introduction to the modern web component APIs and [specifications](https://developer.mozilla.org/en-US/docs/Web/Web_Components) which I content are the future of building reusable components for the web. In this post, we'll take a deeper look at how the Aurelia framework, in particular, uses the web component APIs under the hood, and how you can take advantage of web component features such as the Shadow DOM in your Aurelia applications. This post is organized by the different web component specifications. We'll start with HTML Imports, and gradually work our way down to the Shadow DOM.

# HTML Imports and the Require
[HTML Imports](https://w3c.github.io/webcomponents/spec/imports/) define a method for loading other HTML documents into a parent document. This is very useful in the context of web components when you begin to think of a page as nothing but a hierarchy of bite sized UI widgets composed together. 

You can use HTML imports by adding a `link rel="import"` tag in the head of your page as shown in the below example where we import an `info-card` component into the page. One of the neat things about HTML imports is that you can include everything that the component needs inside the referenced HTML page. This provides consumers of your component with a straightforward way to bring it into your application:

```html
<html>
  <head>
    <link rel="import" href="info-card.html">
  </head>
  <body>
  </body>
</html>
```

![Aurelia template loaders](https://sean-hunter.io/wp-content/uploads/2017/09/aurelia-template-loading.png)