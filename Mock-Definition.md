A mock always has one of the two following formats:

- Static response:
```yaml
- request:
    # A "request" defines characteristics (method, path, query parameters...)
    # that must be matched in order to return the associated response
  response:
    # A "response" will be returned as is when the client request matches
    # the "request" declaration 
```
- Dynamic response:
```yaml
- request:
    # A "request" defines characteristics (method, path, query parameters...)
    # that must be matched in order to return the associated response
  dynamic_response:
    # A "dynamic_response" will be computed from the request made by the client
    # when it matches the "request" declaration
```

# Format of the `request`

The request has the following format:

```yaml
request:
  method: GET    # optional string, defaults to "GET"
  path: /foo/bar # mandatory
  query_params:  # optional map of string lists
    limit: [10]
    offset: [0]
    filter: [foo, bar]
  headers:       # optional map of string lists
    Content-Type: [application/json]
  body: null     # optional string
```

The above request will match the following request:

```sh
curl -XGET \
  --header 'Content-Type: application/json' \
  localhost:8080/foo/bar?limit=10&offset=0&filter=foo&filter=bar
```

Each of the fields of the request can also be defined as a matcher, in order to do dynamic matching. For example, the following request will match all the `GET` requests on the subroutes of `/foo` (`/foo/bar`, `/foo/baz`, ...):

```yaml
request:
  method: GET
  path:
    matcher: ShouldMatch
    value: /foo/.*
```

The list of the available matchers is available [Matchers page](https://github.com/Thiht/smocker/wiki/Matchers).

# Format of the `response`

# Format of the `dynamic_response`