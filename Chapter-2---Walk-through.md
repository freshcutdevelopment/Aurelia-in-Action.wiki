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

