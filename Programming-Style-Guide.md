For if statements, while loops, for loops and foreach loops will have a space between the if, while, for and foreach statements and the opening parenthesis and another space between the closing parenthesis and the opening curly bracket. All variables, methods and functions in the frontend will be named using CamelCase. However, during the development of the application, we came across an interesting problem when implementing eager loading. 

![](https://i.ibb.co/hMjxD6j/Whats-App-Image-2021-09-28-at-11-52-14-AM.jpg)

In this code snipped the eager loading, is the part “with(‘reviews.user’)", when using CamelCase as the name for columns in the database the following issue appeared:

![](https://i.ibb.co/WgC99gM/Whats-App-Image-2021-09-28-at-11-52-22-AM.jpg)

When using “with”, Laravel assumes things like the name of column that is a foreign key. In this example, you can see when the column in reviews to signal who the user of the review is, “userId”, the resulting user is null because Laravel is looking for a column named user_id. With the column renamed to user_id, the results are as followed:

![](https://i.ibb.co/s1x4nfD/Whats-App-Image-2021-09-28-at-11-52-37-AM.jpg)

Now with the column as user_id, the users are loaded that wrote the reviews, meaning a successful eager loading. Another example, is if the name of the column to reference the product of the review is productId, the following error occurs: 

![](https://i.ibb.co/pjxsV20/Whats-App-Image-2021-09-28-at-11-52-58-AM.jpg)

Here it is much easier to see that Laravel assumes that the name of the column that references the product as a foreign key is “the name of the table” _id, i.e.: product_id. After this experience it was decided we would use snake case as the programming style for naming database columns as to prevent issues with this. Also, snake case is the default programming style for SQL (based on SQL documentation). 
