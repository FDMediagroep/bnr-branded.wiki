## How to query

A simple POST request with the GraphQL Query as body is everything you need to query a GraphQL Server.
Examples here:

https://graphql.org/graphql-js/graphql-clients/

Example:

```JavaScript
fetch('/graphql', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Accept': 'application/json',
  },
  body: JSON.stringify({query: "{ hello }"})
})
  .then(r => r.json())
  .then(data => console.log('data returned:', data));
```

```
data returned: Object { hello: "Hello world!" }
```

## Prevent resource hacking/DDOS

* https://github.com/stems/graphql-depth-limit
* https://github.com/pa-bru/graphql-cost-analysis
* https://github.com/teamplanes/graphql-rate-limit
* https://github.com/slicknode/graphql-query-complexity
* https://github.com/4Catalyzer/graphql-validation-complexity