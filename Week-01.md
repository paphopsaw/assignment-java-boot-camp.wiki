## User flow
1. A user enter a product name in a search box "iPhone" and hit "Search"
2. The app will show products the names of which contain "iPhone", which consist of "iPhone 13 128GB Red", "iPhone 12 64GB Blue", and "iPhone 12 128GB Black". The information about each product consists of the **name of the product**, **price**, **image**, and **review score**.
3. The user will click on "iPhone 13 128GB Red" and the app will show detailed information including the **name**, **price**, **image**, **review score**, **description**. The page will show the quantity of "iPhone 13 128GB Red" to be added to cart.
4. The user will choose quantity of **1** and click "Add to cart" (That totals ฿29,900).
5. The user will click the cart and the app will show the information of what's in the cart.
6. From that page, the user will click "Check out". Once the button "Check out" is clicked, the app will show the address already registered to user account.
7. The user will then click confirm, and the app will take the user to payment page. In payment page, the user can choose between paying on delivery, or paying with credit card where the user will need to enter credit card information (card no., name, expiration date, and CCV).
8. The user will use credit card to pay, enter the information, and click "Confirm order". After the user click "Confirm order", the app will display order summary that includes customer name, type of payment, product name, and delivery address.

## APIs
| Method | Url                  | Description          | Sample Valid Request Body | Sample Valid Response Body | 
| ------ | -------------------- | -------------------- | ------------------------- | -------------------------- |
| GET    | /api/products    | Get all products | |[JSON](https://github.com/paphopsaw/assignment-java-boot-camp/blob/main/apiDesign/products.json)
| GET    | /api/product/1  | Get product by id | |[JSON](https://github.com/paphopsaw/assignment-java-boot-camp/blob/main/apiDesign/product.json)
| GET    | /api/products/?search=iPhone     | Get products the names contain search word | |[JSON](https://github.com/paphopsaw/assignment-java-boot-camp/blob/main/apiDesign/products_iPhone.json)
| GET    | /api/user/1 | Get user info | |[JSON](https://github.com/paphopsaw/assignment-java-boot-camp/blob/main/apiDesign/user.json)
| POST   | /api/user/1/cart   | Add item to cart of the user  | [JSON](https://github.com/paphopsaw/assignment-java-boot-camp/blob/main/apiDesign/request/addToCart.json) |[JSON](https://github.com/paphopsaw/assignment-java-boot-camp/blob/main/apiDesign/user_addToCart.json)
| POST   | /api/user/1/checkout | Submit payment | [JSON](https://github.com/paphopsaw/assignment-java-boot-camp/blob/main/apiDesign/request/creditCardPayment.json) |[JSON](https://github.com/paphopsaw/assignment-java-boot-camp/blob/main/apiDesign/user_checkout.json)

## Rough design draft
I don't know how to properly write the scheme, but here's the best draft I can make.
![](https://i.ibb.co/4fhPwxV/IMG-0788.jpg)
[Design draft](https://drive.google.com/file/d/1jO59hQ3GiYN8AmsUF6D0ixo8WrT6Cj_r/view)