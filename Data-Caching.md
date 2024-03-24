## The problem
There are a lot of third-party libraries, that already address the issue of caching data. Tanstack-Query is a strong contender. However, these libraries lack the functionality, that is required for persisting composite data and pushing realtime updates to the rest of the application. 

To illustrate this problem, we will use an example. Suppose you have a data model of User and Todo. In a Todo List View, you would want to list out all of the todo entries and their assignees, using a query that fetches a composite model. In another view, you can list all users. When you opened the todo list view first, you already fetched some user data, that does not need to be fetched again and the cache should account for this. 

# The solution
For this purpose, the cache that we built, stores entities by their type. This means, each composite model is split into its data types and stored separately. 