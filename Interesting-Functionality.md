# 1. Filter products by name.
Using 1 letter or the entire name of the product. The input field is in the product.list file, and the implementation of the search function is done in the ProductController, starting at line 48.

![](https://i.ibb.co/1QQwfL9/Whats-App-Image-2021-11-08-at-1-16-21-PM-1.jpg)

# 2. Popular products section 
On the home page there is a popular products section that randomly selects 6 products from the database to show. The implementation is done in the HomeController on line 13 and in the view home.index and starts on line 18. 

![](https://i.ibb.co/vvNvDDs/Whats-App-Image-2021-11-08-at-1-16-20-PM.jpg)

3. On the home page, there is a section explaining how the Tool Loan Service works and there’s a button that takes you to the product.list page and filters the products to show the tools that are available to loan. This is implemented in the home.index page starting on line 37 and in the ProductController starting on line 54.

4. In the “Create a New Tool Loan” form, instead of having to look back and forth from the list of users in order to find the ID of the user that is loaning the tool, there is a select input field implemented in the form that allows the administrator to quickly select the user. This is implemented in the admin.tool.create file starting on line 24.

5. In the “Create a New Tool Loan” form, instead of having to look back and forth from the list of products in order to find the ID of the product, there is a select input field implemented in the form that allows the administrator to quickly select the product that is being loaned. This is implemented in the admin.tool.create file starting on line 29.

6. In the admin.product.list view that allows administrators to modify products, if the product is part of an existing loan, the delete button does not appear, as if the tool is out on loan, the administrator should no be able to delete and remove the product from the application. This is implemented in the admin.product.list starting on line 44.

7. In the admin.user.list view that allows administrators to modify and delete the users. If the user has a tool out on loan the administrator is not able to delete the account and they would have to return the tool before they could delete the user. This is implemented in the admin.user.list view starting on line 39.

# 8. Balance
In the product.showCart view, the user can see the remaining balance on the account. This is implemented on line 11.

![](https://i.ibb.co/9W2pDXg/Whats-App-Image-2021-11-12-at-7-38-25-PM.jpg)

9. In the product.showCart view, the user can see the total sales price of all the items they currently have in their cart. This is implemented on line 27.

10. In the admin.user.list view, an administrator is able to change the permission access that an account has without having to go into the database to make the change, this is implemented starting on line 89, this is done with radio check buttons in order to make it easier for the administrator.
