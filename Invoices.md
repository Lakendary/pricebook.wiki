# Introduction
In PriceBook, invoices is the main way to capture grocery products (promotions and ad hoc price captures in later version) and the user can manage those invoices by adding, editing and deleting invoices. 
![Screen shot of invoices](https://www.jaderickerts.com/images/projects/pricebook/Invoices%2001.PNG)

# Creating a new invoice
Double click on ![Invoice icon](https://www.jaderickerts.com/images/projects/pricebook/Invoices%2007.PNG) the invoice icon to view all invoices, then click on the *New* button to create a new invoice. 

The following needs to be captured for each product:
* *Store Name* : The store where you bought the groceries. Click the plus button to [add a new store](https://github.com/Lakendary/pricebook/wiki/Stores#creating-a-new-store) if its not already in the drop down list of stores.
* *Invoice Date* : The date on the invoice or receipt
* *Invoice Amount* : The total amount on the invoice, including taxes. This will help to balance the invoice i.e. check that all grocery products were captured, with the correct price.
* *Invoice Number* : The invoice number on the invoice. If the invoice doesn't have an invoice number, click the plus button to generate a random invoice number for you.

Click the *Save* button when you are done entering the relevant information. Click the *Reset* button to clear all fields.

![Screen shot of creating a invoice](https://www.jaderickerts.com/images/projects/pricebook/Invoices%2002.PNG)

# Manage invoice products
Once you entered the relevant invoice information, you are ready to capture the grocery products on the invoice. On the bottom of the window, there is a *Bar Code* field (enter bar code or open product search screen), *Captured Invoice Total* and *Sum of Product Prices* (to assist in balancing the invoice).

![Screen shot of invoice capturing window](https://www.jaderickerts.com/images/projects/pricebook/Invoices%2003.PNG)

## Adding invoice products to existing invoice
There are two ways to capture an invoice product, namely:

### By Bar Code: 
Scanning the invoice product with a hand-held scanner, smart phone camera or by typing in the invoice number. Any product linked to that bar code will be added to the invoice. If the bar code is not found in the database, you can add it to an existing product by searching for it through the [product search window](https://github.com/Lakendary/pricebook/wiki/Invoices/_edit#by-product-search) or by creating a new product by clicking on ![Add product icon](https://www.jaderickerts.com/images/projects/pricebook/Invoices%2008.PNG) the [add product](https://github.com/Lakendary/pricebook/wiki/Products/_edit#creating-a-new-product) icon.
### By Product Search:
If you didn't capture any bar codes for any of the products, you can search for products. Press *Enter* on your keyboard to bring up the product search window. Fill in the search criteria and click *Search* to search by all the fields entered. Click the *Reset* button to clear the search fields.

Once the invoice product is added to the invoice, the following needs to be captured for each product:
* *Quantity* : The total quantity of the product purchased.
* *Weight* : The weight of the product purchased. This will be active only for weighted products.
* *Total Price* : The total price of the product purchased, e.g. one apple is $1,but you bought 3, the total price would be $3.
* *Sale* : If the product was on promotion in the store, mark it as a sale item.

![Screen shot of invoice product details](https://www.jaderickerts.com/images/projects/pricebook/Invoices%2005.PNG)

## Saving Invoice
If all the invoice product are added to the invoice and the prices were entered correctly, the *Captured Invoice Total* and the *Sum of Product Prices* should be equal and the *Save Invoice* button should be active. Click the *Save Invoice* to save the invoice. 

**Take Note:** Once an invoice is saved, it can no longer be edited or deleted.

## Editing an existing invoice product
The user should either be creating a new invoice or editing an existing invoice. Select the invoice product you want to edit and click the *Edit* button to amend the selected invoice product. Edit the existing information in the fields. To reset back to defaults, click the *Reset* button. Click the *Edit* button to save your changes.

## Deleting an existing invoice product
The user should either be creating a new invoice or editing an existing invoice. Select the invoice product you want to delete, then click the *Delete* button to remove the invoice product from the invoice. A message box with details of the invoice product you are about to delete is displayed. Confirm whether it's the right invoice product and click *Yes*. Click *No* or *Cancel* to abort if you no longer wish to delete the selected invoice product.

![Screen shot of deleting an invoice product](https://www.jaderickerts.com/images/projects/pricebook/Invoices%2009.PNG)

# Editing an existing invoice
Double click on ![Invoice icon](https://www.jaderickerts.com/images/projects/pricebook/Invoices%2007.PNG) the invoice icon to view all invoices, select the invoice you want to edit, then click the *Edit* button to amend the selected invoice. Edit the existing information in the fields. To reset back to defaults, click the *Reset* button. Click the *Edit* button to save your changes.

**Take Note:** Only invoices with an *Open* save status can be edited.

# Deleting an existing invoice
Double click on ![Invoice icon](https://www.jaderickerts.com/images/projects/pricebook/Invoices%2007.PNG) the invoice icon to view all invoices, select the invoice you want to delete, then click the *Delete* button to remove the selected invoice. A message box with details of the invoice you are about to delete is displayed. Confirm whether it's the right invoice and click *Yes* to delete the product. Click *No* or *Cancel* to abort if you no longer wish to delete the selected invoice.

**Take Note:** Only invoices with an *Open* save status can be deleted.

![Screen shot of deleting an invoice product](https://www.jaderickerts.com/images/projects/pricebook/Invoices%2006.PNG)