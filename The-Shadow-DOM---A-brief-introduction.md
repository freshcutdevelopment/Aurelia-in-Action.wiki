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