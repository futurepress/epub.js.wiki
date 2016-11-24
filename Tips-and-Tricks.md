## Table of Contents

 - [Generating and Getting Page Numbers](#generating-and-getting-page-numbers)

## Generating and Getting Page Numbers

To use pagination, first you have to generate the page numbers. This will return a promise which completes after the pagination is generated:

````javascript
book.generatePagination().then(function () {
    console.log("The pagination has been generated");
});
````

To have pagination consistent across different window sizes, you can specify a fixed size in pixels for each page:

````javascript
var width = 600;
var height = 600;

book.generatePagination(width, height).then(function () {
    console.log("The pagination has been generated");
});
````

To get the page number of a CFI:

````javascript
book.pagination.pageFromCfi(cfiGoesHere);
/* This returns a page number as an Integer */
````

To get the current page:

````javascript
book.pagination.pageFromCfi(book.getCurrentLocationCfi());
/* This returns a page number as an Integer */
````