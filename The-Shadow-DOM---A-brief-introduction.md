1.1.1	Vanilla Shadow DOM
You can use the Shadow DOM today by using the element.attachShadow method. In listing 12.8, we query for a #componentHost element and then attach a new subtree to it using the element.innerHtml method.
Listing 12.8 using the Shadow DOM web component API – vanilla-shadow-dom.html
<html>
    <head></head>
    <body>
      <p id="component-host"></p> #A
      <script>
        var shadowElement = document.querySelector('#component-host') #B
                                    .attachShadow({mode: 'open'});

        shadowElement.innerHTML = '<span>DOM subtree</span>'; #C
      </script>
    </body>
  </html>
#A node to attach the new #shadowRoot to
#B attach the #shadowRoot to the host DOM element
#C Set the inner HTML of the shadow DOM element 

If we take this one step further and mix this with custom elements, we’ll begin by declaring a simple empty info-card template, <template id="info-card>. This template takes a message as input, which it will render into the template content. We’ll then hook into the createdCallback method, importing the info card node document.importNode(infoCard.content, true), creating a new shadowRoot node this.createShadowRoot() and attaching the new info-card node to the DOM using root.appendChild(infoCardInstance). Finally, we register the new custom element with the DOM using the customElements.define('x-info-card', XInfoCard) method, as shown in listing 12.9. 
Listing 12.9 Using the Shadow DOM with custom elements and HTML templates – shadow-dom-basics.html
<html>   
    <body>
        <template id="info-card"> #A
        </template>
        <script>
            class XInfoCard extends HTMLElement { #B
                static get observedAttributes() { return ['message']; } #C

                attributeChangedCallback(attr, oldValue, newValue) { #D
                    if (attr == 'message') {
                        this.textContent = newValue;
                    }  
                }

                createdCallback(){
                    let infoCard = document.querySelector('#info-card');
                    let infoCardInstance =
                       document.importNode(infoCard.content, true);
                    let root = this.createShadowRoot();   #E              
                    root.appendChild(infoCardInstance);   #E          
                };
            }
            customElements.define('x-info-card', XInfoCard); #F
        </script>

        <x-info-card message="hello world!"></x-info-card> #G
  </body>
</html>
#A Define the info-card HTML template to be used for the custom element
#B Create the info-card custom element by extending HTMLElement
#C Observe the message attribute
#D Listen for changes to the message attribute, and respond by setting the info-card content
#E Create a new #shadowRoot and append the x-info-card element
#F Define the x-info-card element to register it with the browser
#G Use the new custom element

If you copy this HTML into a text file called shadow-dom-basics.html and load it in the browser, you’ll notice that the custom element content has been injected under a shadow root node, meaning that the contents are isolated from any styles applied to the light DOM (the regular DOM outside of the Shadow DOM sub-tree). You can also try this out on GistRun: https://sean-hunter.io/aia-vanilla-shadowdom. Figure 12.2 shows how the info-card custom element contents are now injected underneath a new #shadow-root node. 
Figure 12.2 shows the shadow DOM subtree injected under the x-info-card node.
Anything inside the #shadow-root DOM node is invisible to the light DOM. For example, if we attempted to access the <p>Hello World</p> node using jQuery, we’d receive an empty node list in response. Also, if we applied styles to the <p> tag using CSS in the parent document, our <p> tag in the x-info-card component would also be protected.
1.1.2	Shadow DOM Slots
Apart from isolation, there is another handy feature of the Shadow DOM called slots (chapter 9), which allows you to define a placeholder in your component into which you can inject custom HTML. For example, we could define a header and body slot in the x-info-card template as shown in listing 12.10.
Listing 12.10 Using Shadow DOM slots in HTML templates – info-card.html
<template id="info-card">
   <slot name="header"><h1>To be replaced with header</h1></slot> #A
   <slot name="body"><p>To be replaced with body </p></slot> #B
</template>
#A Define a slot named "header" into which custom header HTML can be projected
#B Define a slot named "body" into which custom body HTML can be projected

You can then use these slots, projecting your own custom HTML fragments into each slot location. The following example shows how you could inject a header and body fragment into the info-card custom element.
Listing 12.11 Using Shadow DOM slots – shadow-dom-basics.html
<html>
    <head></head>
    <body>
        <template id="info-card">
            <style> #A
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
                <slot name="header">To be replaced with header</slot> #B
                <div class="card-body">
                    <slot name="body">
<p>To be replaced with body </p> #C
</slot>
                </div>
            </div>
        </template>
    
        <script>
          customElements.define('x-info-card', #D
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
    
        <x-info-card> #E
            <span slot="header"> #F
                 <h1>slot header content - card 1</h1> #G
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
#A Inline styles applied directly to this custom element only within the shadow root node
#B Define a shadow DOM slot named "header" as a placeholder for header content
#C Define a shadow DOM slot name "body" as a placeholder for body content
#D Define the x-info-card custom element
#E Use the custom element
#F Project the custom heading HTML into the heading slot
#G Project the custom body HTML into the body slot 
With the addition of Shadow DOM slots to our example page, the resulting components now show the HTML fragments that we injected into the header and body slots. You can also try this out using this GitHub Gist https://gist.run/?id=3f05d02942eae360e8e010ea91fee48d  The resulting example looks like figure 12.3.

Figure 12.3 custom HTML is projected into Shadow DOM slots defined in custom templates.
Shadow DOM slots allow you to create custom elements that behave just like standard HTML elements, where you can add nested HTML below the root custom element node. This is very powerful, because it allows you to create reusable high-level components that you can then compose with more specific components. In the case of our info-card, we could potentially create an image-info-card that extends the basic info info-card but projects image-related HTML into the content slots.
