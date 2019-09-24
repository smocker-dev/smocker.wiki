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

# Format of the `response`

# Format of the `dynamic_response`