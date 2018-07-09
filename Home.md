# **Instant Cake**
Identifier tous les acteurs visés par le futur logiciel 
Pour chaque acteur, lister un thème (ambition(s) de l’acteur par rapport à la solution) 
Le logiciel devra contribuer à (ou se substituer) à quelles activités avec quels objectifs (pourquoi)  
finalement avec quelle(s) valeur(s) pour l’acteur ou pour les autres acteurs 
Quels indicateurs permettront de démontrer l’atteinte de la valeur ajoutée 

The application is organised in one only project by now.
It is adviseable to split its contents in several microservices.

## API 
### **Laboratory API**
 
The laboratory api exposes the services to the laboratory application.
It is organised as a proxy and some common classes should be added to its definition.

This api serves the needs of
* the Chef (Chef exécutif)
* the Vice (Sous-chef (adjoint))
* the Branch Chef (Chef de Partie)
* the Clerk (Commis)
* the Carrier (Livreur)

This api interacts with the lower level services to deal with:
* **the product catalog** - the laboratory is responsible for managing the product catalog, recipies and raw materials
 
* **the shop orders** -  the laboratory fires events that make evolve the routinary orders from shops (cancel, execute, deliver) 

* **the customer orders** - the laboratory fires events that make the special orders from customers evolve (cancel, execute, deliver)

* **the laboratory stock** - each order modify the state of the stock of products and raw materials of the laboratory. An order can be refused if the stock is not enough to guarantee the deliver.
 
* **the laboratory todo** - each order modify the daily productions actions of a laboratory operator.

### **Shop API**
 
The shop api exposes the services to the shop application.
It is organised as a proxy and some common classes should be added to its definition.

This api serves the needs of
* the Shop Owner (Gérant)
* the Seller (vendeur, vendeuse)

This api interacts with the lower level services to deal with:
* **the shop orders** - the shops can make orders to laboratories on a daily basis. 

* **the customer orders** - customers can use shops to pass their orders. These orders are special orders and differ from the daily shop orders.

* **the product catalog** - the shops get information from the main product catalog

* **the laboratory stock** - it might be possible for the shop application to query the state of the stock to check if an order is feasible or not.

### **Customer API**
 
The customer api exposes the services to the customer application.
It is organised as a proxy and some common classes should be added to its definition.

This api serves the needs of
* the Customer

This api interacts with the lower level services to deal with:

* **the customer orders** - customers can use the online application to pass their orders. These orders are special orders and differ from the daily shop orders.

* **the product catalog** - the shops get information from the main product catalog

* **the laboratory stock** - it might be possible for the shop application to query the state of the stock to check if an order is feasible or not.


### **Admin API**
 
The admin api exposes the services to the admin application.
It is organised as a proxy and some common classes should be added to its definition.

This api serves the needs of
* the Owner (Patron)

This api interacts with the lower level services to deal with the profitability of recipies, products, shops and laboratories.
The services must be shaped in order to be able to monitor all the activities.

## **Services** 
### **Customer Orders**

This service deals with customer orders.

### **Laboratory Stock**

All laboratory orders will impact on the availability of the products.

This service is useful to control the orders flux, availability and profitability of the assets

### **Laboratory ToDo**
 
This service deals with laboratory todos (i.e. actions to be performed because of daily production)

### **Product Catalog**

This service deals with the product catalog

### **Shop Orders**
 
This service deals with laboratory orders

Shop operators can address their orders to the laboratory by filling an online form
