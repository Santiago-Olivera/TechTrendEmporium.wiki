## Overview

In this project , we integrate it with an external API, in this case [fakestoreapi.com](https://fakestoreapi.com/) to populate our database with products and categories. This integration allows us to have a diverse set of products for demonstration and testing purposes. Here, we document the process of fetching and persisting data from the Fake Store API into our AWS RDS database.

## Integration Process

1. Retrieving Data
We retrieve data from the Fake Store API using its endpoints for products and categories. These endpoints provide JSON responses containing information about products and their respective categories.

Products Endpoint: https://fakestoreapi.com/products
Categories Endpoint: https://fakestoreapi.com/products/categories

2. Data Persistence
Upon retrieval, the data is persisted into our AWS RDS database. We establish a connection to the database and store the products and categories obtained from the Fake Store API. This process ensures that our database is populated with up-to-date information from the API.

3. One-time Execution
The method responsible for fetching and persisting data from the Fake Store API is executed once during the application's lifecycle. It is typically called in the application class to ensure that our database is populated when the application starts.

## Implementation Details
Fetching and Persisting Products
To fetch and persist products from the Fake Store API, we perform the following steps:

1. Make an HTTP GET request to the products endpoint of the Fake Store API.
2. Receive a JSON response containing product data.
3. Parse the JSON response and extract relevant information such as product name, price, description, etc.
4. Connect to our AWS RDS database.
5. Insert the product data into the appropriate table in the database.

Fetching and Persisting Categories
Similarly, to fetch and persist categories from the Fake Store API, we follow these steps:

1. Make an HTTP GET request to the categories endpoint of the Fake Store API.
2. Receive a JSON response containing category data.
3. Parse the JSON response and extract category names.
4. Connect to our AWS RDS database.
5. Insert the category data into the appropriate table in the database.
6. Conclusion


By integrating with the Fake Store API, we ensure that the project has a diverse set of products and categories for users to explore. The one-time execution of the data fetching and persistence process allows us to maintain an updated database without repeatedly querying the API. 