1. What ko function manages the details binding?

 The self.getBookDetail function manages the details binding.

2. How does the code know whether or not to display details?
The if function in <!-- ko if:detail() --> makes sure the details of the book are displayed only when it is not null.

3.  When does the application load the book details? What action triggers the loading?
When the details link is clicked in the application, it triggers the application to load the book details.  In the Views/Home/Index.cshtml, a data-bind element is added to the Details link.  The click action binds click handler for <a> element to the getBookDetail function on the view Model.
