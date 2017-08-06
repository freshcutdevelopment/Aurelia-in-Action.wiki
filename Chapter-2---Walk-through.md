# Introduction

In this walk through we create the initial version of the my-books project using the Aurelia-CLI. 

# Project Creation

Use CLI to generate the project by entering the following commands into your terminal or command prompt:

`au new //Creates new Aurelia project` 

`my-books //Name of the Aurelia project` 

`<ENTER> //Hit enter to select defaults` 

`<ENTER> //Hit enter to create the project` 

`<ENTER> //Hit enter to install project dependencies` 

***

![create project](https://sean-hunter.io/wp-content/uploads/2017/05/ch2_1.png)

***
`au run -watch`

![run application](https://sean-hunter.io/wp-content/uploads/2017/05/ch2_2.png)

***

Replace the contents of the file [app.js](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.1_app.js). This is the ViewModel for the main view of my-books.

```js
export class App {
 
   constructor(){
    this.books = [];
    this.bookTitle = ""; 
  }

  addBook () { 
    this.books.push({Title : this.bookTitle});
    this.bookTitle = "";
    console.log("Book List ", this.books);
  }

}
```
Replace the contents of file [app.html](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.2_app.html)

```html
<template>
  <h1>Add Book</h1>

  <form submit.trigger="addBook()">

    <label for="book-title"></label>

    <input value.bind="bookTitle"
        id="book-title" 
        type="text" 
        placeholder="book title..."> 

    <input type="submit">
    
  </form>
</template>
```
Modified [app.html](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.3_app.html) page to include an un-ordered list of books rendered using a repeat.for binding expression.

```html
<template>
    <h1>Add Book</h1>

    <form submit.trigger="addBook()">

        <label for="book-title"></label>

        <input value.bind="bookTitle"
            id="book-title" 
            type="text" 
            placeholder="book title..."> 

        <input type="submit">

    </form>
    <hr/>

    <ul>
        <li repeat.for="book of books"> ${book.Title} </li>
    </ul>
    
</template>
```
The [add-book.js](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.4_add-book.js) view-model encapsulates the functionality required for adding books to the book-list. This code has been refactored out of the app.js view-model.
```js
import {bindable} from 'aurelia-framework';

export class AddBook {
  
  @bindable books; 

  constructor(){
    this.bookTitle = ""; 
  }

  addBook () {
    this.books.push({Title : this.bookTitle});
    this.bookTitle = "";
  }
}
```
Form for adding new books added to the new [add-book.html](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.5_add-book.html) view. View logic related to adding books refactored into this new component and removed from the app.html file .
```html
<template>
  <h1>Add Book</h1>

  <form submit.trigger="addBook()"> 

    <label for="book-title"></label>

    <input value.bind="bookTitle" 
        id="book-title" 
        type="text" 
        placeholder="book title..."> 

    <input type="submit">

  </form>
</template>
```
The [app.html](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.6_app.js) file has been trimmed down to bare bones now that the logic has been encapsulated into the add-book and book-list components.

```js
export class App {
  constructor(){
    this.books = [];
  }
}

```
The [app.html](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.7_app.html) view is now a lot simpler and just references the new add-book and book-list components that have been split out into separate view, view-model pairs .

```html
<template>
 <require from="add-book"></require>
 <require from="book-list"></require>

 <add-book books.bind="books"></add-book>
 <hr/>
 <book-list books.bind="books"></book-list>
</template>
```
[Books.json](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.8_books.json) file content. To keep things simple the REST API will just return the contents of a flat JSON file to begin with that will be read from file by the HTTP server.

```js
[
  { "title" : "War and Peace"},
  { "title" : "Oliver"},
  { "title" : "Charlie and the Chocolate Factory"}
]
```
Add the [aurelia-fetch-client](https://github.com/aurelia/fetch-client) to the [aurelia_project_aurelia.json](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.9_aurelia.json) file to include it in the vendor bundle using the Aurelia-CLI install command:

```
au install aurelia-fetch-client
```
First implementation of book-api to create class [BookApi.js](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.10_BookApi.js)a BookApi client that fetches data from the back end REST API and returns it asynchronously via the aurelia-fetch-client.

```js
import {HttpClient} from 'aurelia-fetch-client';
import {inject} from 'aurelia-framework';

@inject(HttpClient)
export class BookApi{
  
  constructor(http){
    this.http = http;
  }

  getBooks(){

    return this.http.fetch('books.json')
         .then(response => response.json())
         .then(books => {
           return books;
         });

  }

}
```
The [book-list.js](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.11_book-list.js)view-model modified to fetch book list modified to include the logic to fetch a list of books from the REST API using the BookApi service class.

```js
import {bindable} from 'aurelia-framework';
import {BookApi} from 'book-api';
import {inject} from 'aurelia-framework';

@inject(BookApi)
export class BookList {
  @bindable books;

  constructor(bookApi){
    this.bookApi = bookApi;

    this.bookApi.getBooks().then(savedBooks => {

      savedBooks.map(book => {
        this.books.push(book);
      });

    });
  }
}
```
The [app.js](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.12_app.js) file has been modified to include the route configuration necessary to split the application into a main route and a books route for book-management .

```js
export class App {
  configureRouter(config, router) {
  this.router = router;
  config.title = 'My-Books';
  config.map([ 
   { route: ['', 'home'], name: 'home', moduleId: 'index' },
   { route: 'books', name: 'books', moduleId: 'books' },
  ]);
  }
}
```

The [app.html](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.13_app.html) view has now been simplified to be just a simple shell with a reference to the router-view. 

```html
<template>
 <router-view></router-view>
</template>
```

The [index.js](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.14_index.js) file is the view-model for the home page of our application. At this stage it’s bare bones as we don’t need any functionality here at this point.

```js
export class Index{
}
```
Create a new [index.html](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.15_index.html) view to serve as the new home page for the my-books application. 

```html
<template>
  <h1>My-Books</h1>

    <p>
        My-Books allows you to keep track of the books 
        you've read by adding and rating them as you read.
    </p>

  <a route-href="route: books;">books</a>
</template>
```
Create a new [books.js](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.16_books.js) view-model. This becomes the new host of the book-management logical that previously sat in the app.js view-model as a part of encapsulating all the book management functionality into a new page. 

```js
export class Books {
  constructor(){
    this.books = [];
  }
}
```
Create a new [books.html](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.17_books.html) view. This contains the functionality moved across from the app.html page. All the book-management component references have been moved across to this new encapsulated book management page.

```html
<template>
 <require from="add-book"></require>
 <require from="book-list"></require>

 <h1>Books</h1>
 <add-book books.bind="books"></add-book>
 <hr/>
 <book-list books.bind="books"></book-list> 
</template>
```

The [add-book.html](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.18_add-book.html) component also needs to be modified to fit the new application layout. Remove the heading from this view as it has now been refactored to the parent view (book.html).

```html
<template>
  <form submit.trigger="addBook()">
    <label for="book-title"></label>

    <input value.bind="bookTitle" 
        id="book-title" 
        type="text" 
        placeholder="book title..."> 

    <input type="submit">
  </form>
</template>
```



