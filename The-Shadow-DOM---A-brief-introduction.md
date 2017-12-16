# Vanilla Shadow DOM
You can use the Shadow DOM today by using the `element.attachShadow` method. In listing 12.8, we query for a `#componentHost` element and then attach a new subtree to it using the `element.innerHtml` method.

**Listing 12.8**
```html
<html>
    <head></head>
    <body>
      <p id="component-host"></p> <!-- node to attach the new #shadowRoot to -->
      <script>
        var shadowElement = document.querySelector('#component-host') <!-- attach the #shadowRoot to the host DOM element -->
                                    .attachShadow({mode: 'open'});

        shadowElement.innerHTML = '<span>DOM subtree</span>'; <!-- Set the inner HTML of the shadow DOM element -->
      </script>
    </body>
  </html>
```
If we take this one step further and mix this with custom elements, we’ll begin by declaring a simple empty `info-card` template, `<template id="info-card>`. This template takes a message as input, which it will render into the template content. We’ll then hook into the `createdCallback` method, importing the info card node `document.importNode(infoCard.content, true)`, creating a new `shadowRoot` node `this.createShadowRoot()` and attaching the new `info-card` node to the DOM using `root.appendChild(infoCardInstance)`. Finally, we register the new custom element with the DOM using the `customElements.define('x-info-card', XInfoCard)` method, as shown in listing 12.9. 