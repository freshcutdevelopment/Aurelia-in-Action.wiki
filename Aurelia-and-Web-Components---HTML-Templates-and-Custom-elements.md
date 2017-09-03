In this series we explore the Web Component APIs: HTML Imports, Custom elements, HTML Templates, and the Shadow DOM, seeing how each of these APIs can be used within the context of your Aurelia applications. In this installment, we'll look at the features Aurelia provides around [HTML templates](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/template) and [custom elements](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Custom_Elements).

# HTML Templates
Regardless of which SPA frameworks you use, one of the fundamental requirements involves taking a snippet of HTML (often called a _template_), injecting variable values, and then rendering it to the DOM. The method that I used to use for this back in the [BackboneJS](http://backbonejs.org/) days was to create a JavaScript template:

```js
<script type="text/template" id="greeting-template">
  hello <%= name %>
</script>
```
This template would then be rendered by implementing a Backbone view, which looked the template up by ID using jQuery, and rendered it using the [Underscore.js](http://underscorejs.org/) templating engine. This method (termed Overloading script)  was pioneered by John Resig in his [Micro Templating Utility](http://ejohn.org/blog/javascript-micro-templating/) back in 2008. This approach is actually great for the most part. Because `script` is set to `display:none` by default, nothing is rendered when the template is loaded. It doesn't actually get rendered until we choose to do this with JavaScript - the browser doesn't parse this script as content. Further, the template is _inert_ - the browser doesn't attempt to process the text as JavaScript because the type is set to something other than `text/javascript`. However, this approach does come with a downside. If you take user input and then use then directly set the `.innerHTML` using the rendered template combined with this input it can lead to XSS vulnerabilities. So long as you're aware of these vulnerabilities it's not a problem, but ideally, there would be a standard approach that circumvents it all together. You can find out more about the pros and cons of this template method on the [HTML 5 Rocks - Template Tutorial](https://www.html5rocks.com/en/tutorials/webcomponents/template/).

[HTML templates](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/template) provide a standard way of 