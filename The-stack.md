## Database
Complex data models can be a challenge for performance, if composite models have to be queried. To mitigate this problem, we suggest using a graph database. The first graph database, that comes to mind would be neo4j. While neo4j is a great solution, it is quite costly and not opensourced. Therefore, we recommend an alternative, that serves the same purposes: EdgeDB. It has an easy syntax, is an open source project and provides a powerful query builder Typescript library. SurrealDB would be a good fit, as well, but it does not support encryption of specific fields, as of this writing.

## The frontend "framework"
There are many frontend frameworks and all of them have their pros and cons. Many of them could be argued to handle data better than React does and there is a lot of truth to this - especially considering signal-based updates. However, this library is aimed towards React for a single, very important reason: React has the biggest community. You will find endless third-party libraries that can leverage your applications functionality. Other frameworks simply do not offer this much variety. Furthermore, React is not a framework, but a library, that can be used in other contexts, other than the web. This provides a lot of flexibility for other use cases, that can easily be adapted without having to switch frameworks. Some examples of this would be React Native or React Email.

## Styling
There are numerous solutions for styling your application, but the currently strongest contender would be TailwindCSS. 

## Monorepo
Turborepo

## Auth
Lucia

## Server
tRPC, Express, tRPC Open API

## Searching capability
ElasticSearch