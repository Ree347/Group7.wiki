## User Story #1: 
#### Shopping
As a buyer, I want to be able to shop from a different variety of sellers
Scenario: The user has successfully logged in to their account and is now on the home page of Shoe Shop. They are able to look through the variety of sellers’ products on the application.

#### Task Breakdown:
1.  Create a database for objects 
2.  Create a function that allows sellers to add objects to the database
3.  Create a function for users to view the objects in the database 
4.  Create a function where buyers can buy object of choice 


## User Story #2:
#### Searching
As a buyer, I want to be able to search for products 
Scenario: Given the user has logged in and is at the homepage of Shoe shop. The user can use the search bar to search any specific item they were looking for.

#### Task Breakdown:
1. Create a database for objects 
2. Create a function for user to search specific items by name in the database

## User Story #3:
### Filling Cart
As a buyer, I want to be able to add items to my cart
Scenario: Given the user is logged in, they will be able to add a variety of items to a cart for later purchase. 

#### Task Breakdown:
1. Create a database for objects
1. Create a function that allows user to group items from the database in a list(cart) 
2. Create a function that allows user to remove items from the list(cart)
2. Create a function that allows user to purchase items from list(cart)

## User Story #4:
### Change Price 
As a seller, I should be able to update the price of my products.
Scenario: Given the seller has an account and seller has a product that has been approved by admin and has been listed on the website, seller should be able to update the price of the product
Tasks: 
1. create a database to save products details in it.
2. create a function so that seller can update the price of the product.

## User Story #5:
### Making an Account
As a seller, I should be able to create an account as a seller.
Scenario: Given user has the materials required to create an account, the seller should be able to create a new account
Tasks:
1. create the database that will store seller details in it.
2. Create a function which will invoke seller to enter his details.
3. Create a function that will navigate seller into respective account.

## User Story #6:
### Receive Payment
As a seller, I Should be able to receive payments when my products are sold.
Scenario: Given seller has an account and seller has product approved by admin and seller has products listed on the website and buyers have purchased sellers products and seller has bank information on his/her account then seller should be able to receive payments.

#### Task Breakdown:
1. Create a payment table in database for sellers.
2. Create a function that determines seller has payment information stored in seller account. 
3. Create a function that distributes payments to sellers account each time a buyer purchases seller’s product.

## User Story #7:
### Delete Account
As an admin, I should be able to delete a user’s account. 
Scenario: Given the user is logged in and has admin permissions, when viewing an account hosted on the site, the admin will have the ability to delete the user's account if they are violating any guidelines.

#### Task Breakdown:
1. Create an admin table within store database.
2. Create a function that identifies user is admin.
3. Create a function that will allow admin select accounts.
4. Create a function that will allow admin to delete accounts.

## User Story #8:
### View Sales
As an admin, I should be able to view sales that have been made.
Scenario: Given the user has admin permissions, the user should be able to monitor all sales that have been made to keep track of what is currently popular with buyers.

#### Task Breakdown:
1. Create a table in store database that contains all sales information
2. Create a function that authenticates user is admin.
3. Create a function that will be identify how many times an item has been purchased.

## User Story #9:
### View Accounts 
As an admin, I should be able to view the names and emails of each account created.
Scenario: Given the user has admin permissions, the user should be able to view details of the the users, in case they need to be contacted by an admin for any reason

#### Task Breakdown: 
1. Create a database to hold user information
2. Create a function that verifies user is admin
3. Create a function that returns all usernames and emails of existing accounts

