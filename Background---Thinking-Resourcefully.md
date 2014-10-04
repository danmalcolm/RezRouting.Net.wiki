# Background - Thinking Resourcefully

This section is intended for users new to the concept of REST, resources and routes - you can skim this section or skip ahead to [getting started](#getting-started) if you already _GET_ (cough) resourceful URLs and why you might want to use them.

## Introducing Resources
[REST](http://en.wikipedia.org/wiki/Representational_state_transfer) is an architectural style that can be applied to the development of web service APIs used in machine-to-machine communication. There are a number of constraints that must be met for a web service to be considered truly RESTful. The thing that interests us here is the identification of resources based on  URI structure: 

> Individual resources are identified in requests, for example using URIs in web-based REST systems. 
> From the [Wikipedia Definition](http://en.wikipedia.org/wiki/Representational_state_transfer#Architectural_constraints)

Put simply, a resource is a "thing" within your web application. The "things" in question are quite a varied group and could include abstract concepts, items for sale /products/12345, a message https://twitter.com/lakescoder/status/454604724755390464, a business entity http://crm.example.com/customers/contracts/cheap0001 or an actual file or document /users/phoebe/pics/pic1.png etc. etc..

A "resourceful" approach to structuring your application involves using the web's document-oriented architecture to provide access to and perform actions on these things. An application's resources are accessed using logically structured URL paths that represent the resources and the relationships between them. URLs like /users/phoebe, /users/phoebe/edit and /users/phoebe/albums are resourceful. URLs like "/cgi-bin/products.cgi?uid=2777&aid=36888" or "/index.cfm?fuseaction=albums..." are not... This replicates the web's document oriented structure - using URLs like /users and /users/phoebe, it's as if our web server is providing access to directories and documents.

Each resource can be identified by a URL, which provides access to a representation of the resource. Quoting again from the Wikipedia definition:

> The resources themselves are conceptually separate from the representations that are returned to the client. For example, the server may send data from its database as HTML, XML or JSON, none of which are the server's internal representation, and it is the same one resource regardless.

In the context of a user-facing web application, a resource URL would provide access to a web page containing HTML content representing the resource. In an API designed for machine-to-machine communication, the resource data would be made available in a data format like JSON or XML.

## Forget the REST
This will be the last time we mention REST. Generally, you should forget about REST in the context of user-facing web apps - well, apart from stealing the idea about how you make your resources available and identifying via URLs.

From a purely practical point of view, structuring your application's URLs and controllers / actions in terms of your application's resources and the actions available on them provides a surprisingly wide range of scenarios. From an aesthetic point of view, the URLs look quite nice. 

## Resource URLs
Let's look at some examples of resource-oriented URLs. The following route URLs would be set up to display or provide access to a resource:

- GET /products - display the products resource collection
- GET /products?q=coffee - filter a collection of product resources
- GET /products/1234 - display an individual item within the products resource collection
- GET /products/1234/reviews - display the reviews belonging to a product resource (a collection of nested below an item within the products resource collection)
- GET /profile - display a singular profile resource, containing details of the currently signed-in user
- GET /profile/sessions - display a history of the currently signed-in user's recent sessions (a resource collection nested within a singular resource)

## Resource Types - Singular, Collection and Collection Items
RezRouting is structured around 3 levels or types of resources:

- A _singular_ resource refers to a single "thing" or entity in your application. Singular resources are often implicitly identified by the user's authentication status, e.g. a URL like /profile identifies the profile associated with the currently authenticated user. /shopping-cart might identify the list of items added to a basket tied to a user's session on an e-commerce site.
- A _collection_ resource contains multiple "things" or entities. The collection itself might have child resources. Named in the plural, collections look like a directory in the URL, e.g. /products. 
- A _collection item_ - Both the collection itself and the items within it are resources in their own right. Collection items are nested within their parent collection and identified by an identifier within the URL, /products.

NOTE: RezRouting explicitly separates collections from collection item resources - each have their own separate configuration.

Often, resources are structured within others, using a range of combinations of singular / collection item resources. If our simple product application was structured around product albums, we might make an albums resource available at _/albums_, with products nested beneath.

GET /products/123 - show details of album with ID 123
GET /products/123/reviews - show list of products in album 123
GET /albums/123/products/new - add details of a new product to add to album 123

The same structure works well in other scenarios. A sequence of screens used to input details of an order into a CRM might be structured as follows:

GET  /orders/new - screen to start entering details of a new order
POST /orders - save new order
GET  /orders/123/customer/edit - edit the customer details for order (which has an id of 123)
GET  /orders/123/shipping/edit - edit the shipping address
PUT  /orders/123/shipping/edit - save the shipping address
GET  /orders/123/payments/new - enter details of a new payment to record against the order

## Resource Actions

As well as providing access to resource representations, resource-centric routes can also be used to perform actions on resources.

Here are a few examples of route URLs that might be set up for a simple CRUD-based web application:

- GET /products/new - display a form used to create a new resource in the products collection
- POST /products - add an item to the products collection (the /products/new form is set to POST to this URL)
- GET /products/1234/edit - display a form used to edit an individual item within the collection
- PUT /products/1234 - update an item in the products resource collection (based on data in the /products/1234/edit form)
- GET /sessions/new - display a form used to sign in to a web site - at the time of writing Twitter uses this URL for it's sign-in form
- POST /sessions - authenticate and create a new session - as above, Twitter's sign-in form POSTs to /sessions

For a more complex user-facing web application, a task-based URL structure offers more flexibility when the operations available don't match CRUD semantics:

- GET /products/1234/publish - task screen, used to initiate the publish task of a product resource
- POST /products/1234/publish - perform the publish task (using the details specified in the  /products/1234/publish form)
- GET /products/1234/archive - task screen, used to initiate archiving of a product resource
- POST /products/1234/archive - performs the archive task (using the details specified in the  /products/1234/publish form)
- GET /products/bulk-create - task screen used to add multiple items to the products resource collection
- POST /products/bulk-create - performs the bulk-create task
- GET /products/reviews/approve - task screen used for bulk management of reviews added to all products
- POST /products/reviews/approve - performs the approve task based on form data submitted

Although the use of verbs in URLs isn't recommended for machine-to-machine REST services (Google it!), they are highly appropriate to user-facing web applications. 