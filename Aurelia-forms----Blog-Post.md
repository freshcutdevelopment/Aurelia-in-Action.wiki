# Introducing, Aurelia in Action
Aurelia in Action is a book targeted at teaching you what you need to build compelling, real-world applications in Aurelia from the ground up. The book centres around a fictional virtual bookshelf application (similar to [Goodreads.com](https://www.goodreads.com/)). We start off by creating a bare-bones application via the Aurelia CLI, then progressively layer on various features that user's would want in a virtual bookshelf. By the end of the book we've built out a fully fledged SPA, and become familiar with the many tools available in Aurelia's tool-belt along the way. Some of areas covered include:
* Binding
* Templating
* Custom attributes
* Custom elements
* Value converters
* Binding behaviours
* Working with HTTP
* Routing
* Working with forms
* Inter-component communication patterns 
* Deployment

-- just to name a few. 

In this blog post we'll take a sneak peak at some of the topics covered in chapter 7 - Working with forms. 

# Working with forms in Aurelia
Forms are one of the primary ways that users interact with your website. Well-implemented forms make users happy. Conversely, poorly implemented forms can slow down or stop users activity on your site. You can address two of the main aspects of well-built  forms using Aurelia’s data-binding and validation components. Data-binding can be used to provide rapid feedback, guiding the user on the correct form journey by making their next action obvious. Validation can be used to show users the feedback they need to submit the form in a way that’s unobtrusive and avoids breaking user flow. 

![my-books form ](https://sean-hunter.io/wp-content/uploads/2017/07/Figure_1.1.png)

https://gist.run/?id=c9c19fbe1e147fc39ac864cf0b694fd1