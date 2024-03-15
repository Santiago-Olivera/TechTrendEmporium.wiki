## Overview

The Product Display Page in our project provides shoppers with a seamless browsing experience by displaying products in a paginated manner. Additionally, shoppers can filter products by category and order them based on price or title. This documentation outlines the functionality of the Product Display Page and the implementation of category filters along with optional ordering parameters.

## Product Display Page
Pagination Implementation

When a shopper makes a GET request to the endpoint api/store/products, they are presented with a page displaying products. The pagination feature ensures that only a limited number of products are displayed initially, typically about 6 products per page. A button or parameter, managed from the backend, allows users to navigate to the next page, thereby fetching the next set of products. This implementation enables users to explore a larger selection of products gradually.

Category Filters

Each product in our database is associated with a category. The Product Display Page includes a category filter feature, allowing users to narrow down their product search based on specific categories of interest. Shoppers can consume the same endpoint (api/store/products) with a category parameter, like so: api/store/products?category={selected_category}. This request returns all products belonging to the specified category, enabling users to focus on products within a particular category.

## Optional Ordering Parameters

In addition to category filtering, users have the option to order products based on price or title. Two optional parameters, price and title, can be included in the request URL to specify the desired order. For example, users can order products by price in ascending order using the following endpoint: api/store/products?price=asc. Similarly, they can order products by title in descending order by including the parameter title=desc.

## Implementation Details

Data Manipulation

Unlike the initial integration with the Fake Store API, where data was fetched externally, the Product Display Page and category filters operate on data directly from our database. This ensures faster access to product information and greater control over data presentation.

Backend Handling

In the backend, the pagination, category filtering, and optional ordering logic are implemented to handle incoming requests and retrieve relevant data from the database. Pagination logic determines which subset of products to display based on the page number requested by the user. Category filtering logic filters products based on the specified category parameter, returning only those products that belong to the selected category. Optional ordering parameters enable users to customize the order in which products are displayed, enhancing their browsing experience.

## Conclusion

The Product Display Page and category filters, along with optional ordering parameters, enhance the shopping experience for users by providing them with a convenient way to browse and find products of interest. The implementation of pagination ensures that users can explore a larger selection of products without overwhelming them with too much information at once. Meanwhile, category filters and optional ordering parameters enable users to refine and customize their product search, making it easier to find items within specific categories and order them according to their preferences. These features contribute to a user-friendly and efficient e-commerce platform.
