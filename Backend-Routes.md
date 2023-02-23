## HTML
+ ```GET / ``` - ```StaticPagesController#FrontendIndex```
## API Endpoints
```users```
 + ```GET /api/users``` -  Current user show page
+ ```POST /api/users```- Sign Up 

```session```
+ ```POST /api/session```- Sign In
+ ```DELETE /api/session```- Sign Out

```products```
+ ```GET /api/products```- returns all products
+ ```GET /api/products/:product_id```- Returns Specified Product

```categories```
+ ```GET /api/categories/``` - returns all categories
+ ```GET /api/categories/:id``` - returns a specific category page


```Reviews```
+ ```POST /api/reviews```- Create a Review
+ ```PATCH /api/reviews/:id``` - Update a Review
+ ```DELETE api/reviews/:id``` - Delete a Review

```Cart_items```
+ ```GET /api/cart_items/```- Returns current_users Cart
+ ```POST /api/cart_items```- Adds new item to cart
+ ```PATCH /api/cart_items/:id``` - Update item(s) in Cart
+ ```DELETE /api/cart_items/:id``` - Delete item(s) in Cart