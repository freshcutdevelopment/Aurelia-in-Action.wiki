As you may have read in one of my previous posts on using [Aurelia's Shadow DOM slots](https://sean-hunter.io/2017/09/08/web-components-and-aurelia-the-shadow-dom/), I'm a big fan of using content projection to eliminate boilerplate code in component libraries. Shadow DOM slots allow you to create templated components which effectively allow you to create a blueprint high-level component which you can then project custom HTML into at various slots. 

However, one drawback of slots is that they're not supported inside of repeaters and other template controllers. This drawback is due to the way the standard is written, so we're unlikely to see direct support for shadow DOM slots in repeaters anytime soon (unless or until the standard is modified to support this). Aurelia provides a workaround for this in the form of [replaceable parts](http://davismj.me/blog/semantic-template-parts/). Replaceable parts allow you to define a `replaceable` attribute to indicate that a template has a replaceble part and the `part` attribute to indicate which part can be replaced. In the course of my investigation on this topic I found a really cool example of how you can create a templated list in Aurelia by creating a custom element which uses the `processContent` attribute to transform the template content into a replacement part. This allows the consumer of the templated element to use it without being aware that it is using the replaceable part API under the hood, leading to a much less intrusive developer experience for component consumers. In this blog post, we'll implement a Bootstrap 4 `list-group` custom element which uses the replaceable part API to allow consumers to inject custom HTML for each list item. The custom HTML we'll inject will be a `pokemon` custom element, which renders pokemon details such as name, image, and so on. 

![](https://sean-hunter.io/wp-content/uploads/2017/09/replaceable-parts.png)
You can see this in action at this [Gist](https://gist.run/?id=1f8c0481eed9c8619fa7ec2667749e2b).

## Creating the list-group custom element
To begin, we'll create a custom element which uses the `processContent` custom attribute to replace the custom element content, transforming it into a replaceable part. You'll notice that we're importing the `{FEATURE}` module from the `aurelia-pal` package to ensure that the `<template>` element exists (it doesn't in IE). A cleaner way to do this would be to use the `DOM.createTemplateElement` introduced in the late [late August Aurelia release](http://blog.aurelia.io/2017/08/30/aurelia-release-notes-late-august-2017/).The `DOM.createTemplateElement` method creates method polyfills this element type and creates one for you, returning a new element of type `HTMLElement`. 

The `processContent(processor: boolean | Function)` decorator takes either a boolean (which can be used to tell the templating engine not to process the content of the template because you want to manage this yourself), or a function which can be used to process the content. In this case, we're creating a `makePartReplacementFromContent` function which we'll use to do the template transformation. This example custom element is taken pretty much verbatim from a [Stack Overflow answer](https://stackoverflow.com/questions/43306744/using-custom-element-content-as-item-template/43325889#43325889) by Jeremy Danyow (the current owner of Aurelia's binding engine). 
```js
import {bindable, processContent} from 'aurelia-templating';
import {FEATURE} from 'aurelia-pal';

//This custom attribute was created by Jeremy Danyow as a part of this
//stackoverflow answer https://stackoverflow.com/questions/43306744/using-custom-element-content-as-item-template/43325889#43325889
@processContent(makePartReplacementFromContent)
export class ListGroup {
  @bindable itemsSource = null;
  @bindable defaultValue = model => "";
  
}

function makePartReplacementFromContent(viewCompiler, viewResources, element, behaviorInstruction) {
  const content = element.firstElementChild;
  if (content) {
    
    //note: In the latest version of aurelia this can be done in a cleaner way using DOM.createTemplateElement() method.
    const template = document.createElement('template');
    
    // support browsers that do not have a real <template> element implementation (IE)
    FEATURE.ensureHTMLTemplateElement(template);
    
    // indicate the part this <template> replaces.
    template.setAttribute('replace-part', 'item-template');
    
    // replace the element's content with the <template>
    element.insertBefore(template, content);
    element.removeChild(content);
    template.content.appendChild(content);

    return true;
  }
}
```
Next, we need to create the corresponding HTML template for this custom element view-model. This is a basic Bootstrap 4 list-group, the secret sauce is this bit `<template replaceable part="item-template">${defaultValue(item)}</template>` which defines a replaceble template to be used for each list item. The `part` to be replaced is the `item-template` which as you'll remember we referenced in the view-model. We've also defined a `defaultValue` method (passed by the consumer) which is used to specify a default value in case the consumer doesn't include any element content `${defaultValue(item)}`. We'll use this to render the Pokemon's name in the default case:

```html
<template>
  <ul class="list-group">
    <li repeat.for="item of itemsSource" class="list-group-item">
      <template replaceable part="item-template">${defaultValue(item)}</template>
    </li>
  </ul>
</template>
```
## Creating the pokemon custom element

For the custom element itself we'll create an HTML only custom element `<pokemon>` which uses a [surrogate behavior](http://aurelia.io/hub.html#/doc/article/aurelia/templating/latest/templating-custom-elements/5) to create a `model` binding on the `template` element:

```html
<template bindable="model">
    <div class="d-flex w-100 justify-content-between">
      <h5 class="mb-1 ${model.color}">${model.name}</h5>
      <small>${model.category}</small>
    </div>
    <hr/>
    <div class="d-flex w-100 justify-content-between">
      <img src="${model.imageSource}"/> 
      <p class="mb-1">
        ${model.description}
      </p>
    </div>
</template>        
```
## Putting it all together
With the templated `list-group` custom element and the `pokemon` custom element defined we can now `require` both of these into the `app.html` root view. The `list-group` can either be templated (by injecting custom HTML into the `<list-group>` node), or non-templated (by specifying a function used to get the text representation of the item). It's worth noting here that we could inject any HTML under the `list-group` element. For example we could do something like `<h2>${item.name}</h2>` to achieve a different effect.

**app.html**
```html
<template>
  <require from="style.css"></require>
  <require from="list-group"></require>
  <require from="pokemon.html"></require>
  
  <section>
    <h1>${message}</h1>
    
    <hr/>
    <h3>custom template</h3>
    <list-group items-source.bind="pokemonItems">
      <pokemon model.bind="item"></pokemon>
    </list-group>
    
    <hr/>
    <h3>default template</h3>
    <list-group items-source.bind="pokemonItems" 
                default-value.bind="defaultValue">
    </list-group>
  </section>
</template>

```
## In summary
You can use Aurelia's content projection to create custom elements that feel just like native DOM elements and are flexible enough to use as blueprints to create more specific kinds of elements. Because of Aurelia's extensibility, we were able to overcome what at first seemed a framework limitation by using the `processContent` attribute to override the default way that the templating engine processes template content. This is only one example of how you can override Aurelia's default behavior. Using other decorators such as `customElement`, `customAttribute`, `inlineView`, and `noView` there is much more you can do.

