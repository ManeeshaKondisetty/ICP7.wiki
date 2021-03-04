# ICP-7 Mean Stack Application

***
In this ICP I have worked on MongoDB,Express, Node.js, Angular in order to complete the application. This is a basic **Book Collection Record** which can be maintained at libraries or personally as well.

**CRUD operations** were used to maintain the book details. A user can enter the details of a book, edit it and delete it as well from the database. 

Home page consists of the list of books.

![](https://github.com/ManeeshaKondisetty/ICP7/blob/main/LibraryManagementSystem/src/assets/icp1.png)

When user clicks on "Add Book" button, it routes to the page where you can add details for the book and insert into the list.

![](https://github.com/ManeeshaKondisetty/ICP7/blob/main/LibraryManagementSystem/src/assets/icp3img.png)

Once the details are saved, book details will be displayed where the user can edit or delete the book.

![](https://github.com/ManeeshaKondisetty/ICP7/blob/main/LibraryManagementSystem/src/assets/icp5img.png)

If user wishes to edit the details, he will be routed to a page with the previous details stored in the db. Once, the editing is over, user can navigate to the list.

![](https://github.com/ManeeshaKondisetty/ICP7/blob/main/LibraryManagementSystem/src/assets/icp8img.png)

Same way, when user wishes to delete a book in the book details page, the book will be deleted from the list.

Below is the code excerpt, where details are displayed on edit book page.

```
  ngOnInit() {
    this.api.getBook(this.route.snapshot.params['id']).subscribe(bookDetail => {
      this.bookForm = this.formBuilder.group({
        'isbn': bookDetail.isbn,
        'title': bookDetail.title,
        'description': bookDetail.description,
        'author': bookDetail.author,
        'publisher': bookDetail.publisher,
        'published_year': bookDetail.published_year
      });

    });
```

Below is the code excerpt to save the edited data.

```
router.put('/:id', function (req, res, next) {
  Book.findByIdAndUpdate(req.params.id, req.body, function (err, post) {
    if (err) return next(err);
    res.json(post);
  });
});
```
Below is the code excerpt to delete a book.
```
 deleteBook(id) {
    this.api.deleteBook(id)
      .subscribe(res => {
          console.log('ahgjgd' + res);
          alert("subscribe");
        }, (err) => {
          console.log('ahgjgd' + err);
        }
      );
    this.router.navigate(['/books']);

  }

```
Below is the code excerpt for sending the API call to delete book details.
```
router.delete('/:id', function (req, res, next) {
  Book.findByIdAndRemove(req.params.id, req.body, function (err, post) {
    if (err) return next(err);
  });

});
```

Below is the code excerpt for sending the API call to update book details.
```
router.put('/:id', function (req, res, next) {
  Book.findByIdAndUpdate(req.params.id, req.body, function (err, post) {
    if (err) return next(err);
    res.json(post);
  });
});

```