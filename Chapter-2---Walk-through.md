# Introduction

In this walk through we create the initial version of the my-books project using the Aurelia-CLI. 

# Project Creation

Use CLI to generate the project by entering the following commands into your terminal or command prompt:

`au new`

`my-books`

`<ENTER>`

`yes`

`yes`

***

![create project](https://sean-hunter.io/wp-content/uploads/2017/05/ch2_1.png)

***
`au run -watch`

![run application](https://sean-hunter.io/wp-content/uploads/2017/05/ch2_2.png)

***

Replace the contents of the file [app.js](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.1_app.js). This is the ViewModel for the main view of my-books.

```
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

```
<template>
  <h1>Add Book</h1>

  <form submit.trigger="addBook()"> #a

    <label for="book-title"></label>

    <input value.bind="bookTitle" #b
        id="book-title" 
        type="text" 
        placeholder="book title..."> 

    <input type="submit">
    
  </form>
</template>
```
Modified [app.html](https://github.com/freshcutdevelopment/Aurelia-in-Action/blob/master/Chapter-2/Listing_2.3_app.html) page to include an un-ordered list of books rendered using a repeat.for binding expression.

```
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
```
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
```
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