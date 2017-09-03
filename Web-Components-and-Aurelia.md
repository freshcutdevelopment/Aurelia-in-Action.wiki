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
For example, Google provides a [Google maps Polymer component](https://www.webcomponents.org/element/GoogleWebComponents/google-map) which makes it trivial to add Google maps to your website without the need for an IFrame. All that's required is to include an HTML import statement to load the web component:

```html
<link rel="import" href="google-map.html">
```
This is all well and good, but how does it apply to Aurelia? Like many subsystems within the Aurelia framework, Aurelia's template loading system uses a plugin model. There is a base template loader called `loader` which defines the common template loading interface. Other loaders, including the `text-template-loader`, `aurelia-webpack-loader` and `html-import-template-loader`, each implement this standard interface, as shown in the below diagram:

![Aurelia template loaders](https://sean-hunter.io/wp-content/uploads/2017/09/aurelia-template-loading.png)

As you can see, Aurelia supports an `html-import-template-loader` which is specifically designed to allow you to include vanilla and Polymer web components easily within your Aurelia applications. From the [HTML import template loader source](https://github.com/aurelia/html-import-template-loader/blob/master/src/aurelia-html-import-template-loader.js) this loader works by creating a new `link rel='import'` element as we saw in the above `google-map` component example and asynchronously loads the target HTML component:

```js
  _importDocument(entry) {
    return new Promise((resolve, reject) => {
      let frag = DOM.createDocumentFragment();
      let link = DOM.createElement('link');

      link.rel = 'import';
      link.href = this.linkHrefPrefix + entry.address;
      frag.appendChild(link);

      this._importElements(frag, link, () => resolve(link.import));
    });
```