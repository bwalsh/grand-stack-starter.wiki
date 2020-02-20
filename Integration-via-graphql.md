

This project explores the possibilities of using graphql as an integration platform.
Note, neo4j and elasticsearch are used as prototypical backend technologies, but the focus here is on [apolloserver's graphql server and federation](https://www.apollographql.com/docs/apollo-server/federation/introduction/).


## Use Cases:
* BMEG Centralized graph with multiple data sources
* CDA Federated graph

## Feature sets
The following facilities are available 'out of the box':
* Centralized graph
  * graphql -> cypher | any
  * graphql -> specialized graph traversals 
* Federated graph
  * Separation of concerns
  * Tracing and query plans 
* Introspection
  * generated resolvers


### Setup

* clone this repository, change to the `integration` branch
* startup
```
# start all services
docker-compose up -d
# seed neo4j and elastic
docker-compose run api npm run seedDb
```
* useful endpoints
  * [graphql playground (centralized graph)](http://localhost:4001/graphql)
  * [neo4j browser](http://localhost:7474/browser/)
  * [kibana browser](http://localhost:5601)
  * [graphql playground (federated graph)](http://localhost:4000/graphql)


### Centralized graph, a multi datasource graph

This project `/api` available in the [graphql playground](http://localhost:4001/graphql) uses the provided sample project and extends it by adding:
* a new method to `searchUsers()` in elasticsearch and start graph traversals from there.
* a new property to `UsersMetrics` to retrieve metrics on a user from an external service when the field `User.metrics` is traversed.

#### After running seedDb

**graph**

![image](https://user-images.githubusercontent.com/47808/74875140-a0c6f200-5316-11ea-97b3-8a528be240d2.png)

**search index**

![image](https://user-images.githubusercontent.com/47808/74877138-c86b8980-5319-11ea-976e-126010697622.png)


**resolvers**
 
![image](https://user-images.githubusercontent.com/47808/74875456-2480de80-5317-11ea-8db0-b74c677f0be7.png)

**use cases**

In [searchUsers()](https://github.com/bwalsh/grand-stack-starter/blob/integration/api/src/schema.graphql#L54-L55) we pass an arbitrary query to elastic and retrieve the user_id of any hit.  The [ids are then passed](https://github.com/bwalsh/grand-stack-starter/blob/integration/api/src/index.js#L83) to the graph to start the traversal using the provided [neo4jgraphql api](https://grandstack.io/docs/neo4j-graphql-js-api.html#neo4jgraphqlobject-params-context-resolveinfo-debug-executionresult-https-graphqlorg-graphql-js-execution-execute)

As a result, the user can perform queries such as:

```
# two users wrote reviews that mention the business name "Ninja Mike's"
{
  searchUsers(q: "Ninja") {id name}
}

# the server log shows the search query, resulting ids and the cypher query
>>> server log
api_1            | searchUsers: ---------------------
api_1            | from elastic q=Ninja ids:[ 'u1', 'u3' ]
api_1            | 2020-02-19T21:46:50.983Z neo4j-graphql-js MATCH (`user`:`User`) WHERE `user`.`id` IN $id RETURN `user` { .id , .name } AS `user`
api_1            | 2020-02-19T21:46:50.984Z neo4j-graphql-js {
api_1            |   "offset": 0,
api_1            |   "first": -1,
api_1            |   "id": [
api_1            |     "u1",
api_1            |     "u3"
api_1            |   ]
api_1            | }

>>> returned to user
{
  "data": {
    "searchUsers": [
      {
        "id": "u1",
        "name": "Will"
      },
      {
        "id": "u3",
        "name": "Jenny"
      }
    ]
  }
}
```

Here we introduce [UserMetrics](https://github.com/bwalsh/grand-stack-starter/blob/integration/api/src/schema.graphql#L13-L21) a simulation of additional `aggregation` data is pulled in from an external source.

In this query the flow is:
[external source]->[graph]->[external source]

```

{
  searchUsers(q: "Ninja") {id name metrics {reviews_length} }
}
# the server log shows the search query, resulting id, the cypher query and then the call back for aggregation
>>> server log
api_1            | searchUsers: ---------------------
api_1            | from elastic q=Ninja ids:[ 'u1', 'u3' ]
api_1            | 2020-02-19T21:53:44.039Z neo4j-graphql-js MATCH (`user`:`User`) WHERE `user`.`id` IN $id RETURN `user` { .id , .name } AS `user`
api_1            | 2020-02-19T21:53:44.039Z neo4j-graphql-js {
api_1            |   "offset": 0,
api_1            |   "first": -1,
api_1            |   "id": [
api_1            |     "u1",
api_1            |     "u3"
api_1            |   ]
api_1            | }
api_1            | User.metrics: ---------------------
api_1            |   parent: User: { name: 'Will', id: 'u1' }
api_1            | User.metrics: ---------------------
api_1            |   parent: User: { name: 'Jenny', id: 'u3' }
api_1            | from elastic q=id:('u1') metrics:[ { id: 'u1', reviews_length: 3 } ]
api_1            | [ { id: 'u1', reviews_length: 3 } ]
api_1            | from elastic q=id:('u3') metrics:[ { id: 'u3', reviews_length: 3 } ]
api_1            | [ { id: 'u3', reviews_length: 3 } ]

>>> returned to user
{
  "data": {
    "searchUsers": [
      {
        "id": "u1",
        "name": "Will",
        "metrics": {
          "reviews_length": 3
        }
      },
      {
        "id": "u3",
        "name": "Jenny",
        "metrics": {
          "reviews_length": 3
        }
      }
    ]
  }
}
```

In this final example, we extend the graph traversal and note the [**edges**](https://github.com/bwalsh/grand-stack-starter/blob/integration/api/src/schema.graphql#L39) that are used to complete the traversal is extended **in a single query** as we request additional data.

```
{
  searchUsers(q: "Ninja") {id name reviews {business {name categories {name}}} }
}
>>>
api_1            | 2020-02-19T22:03:51.730Z neo4j-graphql-js MATCH (`user`:`User`) WHERE `user`.`id` IN $id RETURN `user` { .id , .name ,reviews: [(`user`)-[:`WROTE`]->(`user_reviews`:`Review`) | user_reviews {business: head([(`user_reviews`)-[:`REVIEWS`]->(`user_reviews_business`:`Business`) | user_reviews_business { .name ,categories: [(`user_reviews_business`)-[:`IN_CATEGORY`]->(`user_reviews_business_categories`:`Category`) | user_reviews_business_categories { .name }] }]) }] } AS `user`
api_1            | 2020-02-19T22:03:51.730Z neo4j-graphql-js {
api_1            |   "offset": 0,
api_1            |   "first": -1,
api_1            |   "id": [
api_1            |     "u1",
api_1            |     "u3"
api_1            |   ]
api_1            | }
```


### Federation

A separate use case is available at `/federation`.

A [single data graph](https://principledgraphql.com/integrity#1-one-graph) that provides a unified interface for querying all of your backing data sources. This allows clients to fetch data from any number of sources simultaneously, without needing to know which data comes from which source.


* This is the graph that is presented to the user:

![image](https://user-images.githubusercontent.com/47808/74881860-f3a6a680-5322-11ea-8b9e-801ad15872d8.png)

![image](https://user-images.githubusercontent.com/47808/74881761-c1954480-5322-11ea-8d06-465823464dcb.png)

* This is the graph that is implemented in the remotes:

![image](https://user-images.githubusercontent.com/47808/74881913-04efb300-5323-11ea-9b5c-b9181eb4d620.png)

* The [code for the gateway](https://github.com/bwalsh/grand-stack-starter/blob/integration/federation/gateway.js#L4-L37) is very simple.

* The [code in each endpoint](https://github.com/bwalsh/grand-stack-starter/blob/integration/federation/services/inventory/index.js#L5-L10) to implement separation of concerns is mostly implemented by [configuration directives](https://www.apollographql.com/docs/apollo-server/federation/core-concepts/)

Example:

```
This query:
{
  topProducts { name reviews {body author {name}}  }
}

>>>produces this query plan
QueryPlan {
  Sequence {
    Fetch(service: "products") {
      {
        topProducts {
          name
          __typename
          upc
        }
      }
    },
    Flatten(path: "topProducts.@") {
      Fetch(service: "reviews") {
        {
          ... on Product {
            __typename
            upc
          }
        } =>
        {
          ... on Product {
            reviews {
              body
              author {
                __typename
                id
              }
            }
          }
        }
      },
    },
    Flatten(path: "topProducts.@.reviews.@.author") {
      Fetch(service: "accounts") {
        {
          ... on User {
            __typename
            id
          }
        } =>
        {
          ... on User {
            name
          }
        }
      },
    },
  },
}

```

![image](https://user-images.githubusercontent.com/47808/74883504-f22aad80-5325-11ea-8106-e69401677a15.png)


### SNAFU:

* The introspection implemented by neo4j and the federation directives are not completely compatible out of the box.  [Workarounds exist](https://github.com/neo4j-graphql/neo4j-graphql-js/pull/283), but at I have not had a chance to delve into it.

### NEXT STEPS:

* Authorization:  How to integrate with gen3?
  * [graphql-federation](https://www.apollographql.com/docs/apollo-server/security/authentication/#schema-authorization)
  * [graphql-neo4j](https://grandstack.io/docs/neo4j-graphql-js-middleware-authorization.html)

* GRIP: 
  * Using the same [toolkit](https://github.com/graphql-compose/graphql-compose) as neo4j used,  can we implement a graphql->grip endpoint?




