You can use the Shadow DOM today by using the `element.attachShadow` method. In listing 1, we query for a `#componentHost` element and then attach a new subtree to it using the `element.innerHtml` method.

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
**Listing 1 using the Shadow DOM web component API – vanilla-shadow-dom.html**

If we take this one step further and mix this with custom elements, we’ll begin by declaring a simple empty `info-card` template, `<template id="info-card>`. This template takes a message as input, which it will render into the template content. We’ll then hook into the `createdCallback` method, importing the info card node `document.importNode(infoCard.content, true)`, creating a new `shadowRoot` node `this.createShadowRoot()` and attaching the new `info-card` node to the DOM using `root.appendChild(infoCardInstance)`. Finally, we register the new custom element with the DOM using the `customElements.define('x-info-card', XInfoCard)` method, as shown in listing 2. 

```html
<html>   
    <body>
        <!-- Define the info-card HTML template to be used for the custom element -->
        <template id="info-card">
        </template>
        <script>
             //Create the info-card custom element by extending HTMLElement
            class XInfoCard extends HTMLElement {
                static get observedAttributes() { return ['message']; } //Observe the message attribute
                
                //Listen for changes to the message attribute, and respond by setting the info-card content
                attributeChangedCallback(attr, oldValue, newValue) {
                    if (attr == 'message') {
                        this.textContent = newValue;
                    }  
                }

                createdCallback(){
                    let infoCard = document.querySelector('#info-card');
                    let infoCardInstance =
                    document.importNode(infoCard.content, true);
                    //Create a new #shadowRoot and append the x-info-card element
                    let root = this.createShadowRoot();                 
                    root.appendChild(infoCardInstance);          
                };
            }
            //Define the x-info-card element to register it with the browser
            customElements.define('x-info-card', XInfoCard); 
        </script>
        <x-info-card message="hello world!"></x-info-card> <!--  Use the new custom element -->
  </body>
</html>
```
**Listing 2 Using the Shadow DOM with custom elements and HTML templates – shadow-dom-basics.html**

If you copy this HTML into a text file called `shadow-dom-basics.html` and load it in the browser, you’ll notice that the custom element content has been injected under a shadow root node, meaning that the contents are isolated from any styles applied to the light DOM (the regular DOM outside of the Shadow DOM sub-tree). You can also try this out on [GistRun](https://sean-hunter.io/aia-vanilla-shadowdom). Figure 1 shows how the info-card custom element contents are now injected underneath a new `#shadow-root` node. 

![](https://sean-hunter.io/wp-content/uploads/2017/09/shadow-dom.png)
**Figure 1 shows the shadow DOM subtree injected under the x-info-card node.**

Anything inside the `#shadow-root DOM` node is invisible to the light DOM. For example, if we attempted to access the `<p>Hello World</p>` node using jQuery, we’d receive an empty node list in response. Also, if we applied styles to the `<p>` tag using CSS in the parent document, our `<p>` tag in the `x-info-card` component would also be protected.

#Shadow DOM Slots
Apart from isolation, there is another handy feature of the Shadow DOM called slots (chapter 9), which allows you to define a placeholder in your component into which you can inject custom HTML. For example, we could define a header and body slot in the `x-info-card` template as shown in listing 3.

```html
<template id="info-card">
   <!-- Define a slot named "header" into which custom header HTML can be projected -->
   <slot name="header"><h1>To be replaced with header</h1></slot>
   
   <!-- Define a slot named "body" into which custom body HTML can be projected -->
   <slot name="body"><p>To be replaced with body </p></slot>
</template>
```
**Listing 3 Using Shadow DOM slots in HTML templates – info-card.html**

You can then use these slots, projecting your own custom HTML fragments into each slot location. The following example shows how you could inject a header and body fragment into the `info-card` custom element.



```html
<html>
    <head></head>
    <body>
        <template id="info-card">
            <!-- Inline styles applied directly to this custom element only within the shadow root node -->
            <style> 
                .card-content { 
                    border:1px solid grey;    
                    width: 500px;
                    height: 150px;
                    margin-bottom:10px;
                    padding:20px;
                    color: #777;
                    background-color: #F7F7F7;
                    font-family: 'Source Sans Pro', 
                     Helvetica, 'Open Sans', sans-serif;
                } 
                
                .card-body{
                    background-color:white;
                    padding:10px;
                    padding-bottom: 30px;
                }
            </style>
            <div class="card-content">
                <!-- Define a shadow DOM slot named "header" as a placeholder for header content -->
                <slot name="header">To be replaced with header</slot>
                <div class="card-body">
                    <slot name="body"> <!-- Define a shadow DOM slot name "body" as a placeholder for body content -->
<p>To be replaced with body </p> 
</slot>
                </div>
            </div>
        </template>
    
        <script>
          customElements.define('x-info-card', //Define the x-info-card custom element
            class extends HTMLElement {
                constructor() {
                super();
                var template = document
                    .getElementById('info-card')
                    .content;
                const shadowRoot = this.attachShadow({mode: 'open'})
                    .appendChild(template.cloneNode(true));
            }
        });
        </script>
    
        <x-info-card> <!-- Use the custom element -->
            <span slot="header"> <!-- Project the custom heading HTML into the heading slot -->
                 <h1>slot header content - card 1</h1> <!-- Project the custom body HTML into the body slot -->
            </span>
            <span slot="body">
                 <span>slot body content - card 1</span>
            </span>
        </x-info-card>
    
        <x-info-card>
            <span slot="header">
                 <h1>slot header content - card 2</h1>
            </span>
            <span slot="body">
                 <span>slot body content - card 2</span>
            </span>
        </x-info-card>
    </body>
</html>
```
**Listing 12.11 Using Shadow DOM slots – shadow-dom-basics.html**

With the addition of Shadow DOM slots to our example page, the resulting components now show the HTML fragments that we injected into the header and body slots. You can also try this out using this GitHub Gist https://gist.run/?id=3f05d02942eae360e8e010ea91fee48d  The resulting example looks like figure 2.

![](https://sean-hunter.io/wp-content/uploads/2017/09/shadow-dom-slots.png)

**Figure 2 custom HTML is projected into Shadow DOM slots defined in custom templates.**

Shadow DOM slots allow you to create custom elements that behave just like standard HTML elements, where you can add nested HTML below the root custom element node. This is very powerful because it allows you to create reusable high-level components that you can then compose with more specific components. In the case of our info-card, we could potentially create an `image-info-card` that extends the basic info info-card but projects image-related HTML into the content slots.