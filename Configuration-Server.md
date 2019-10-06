smocker exposes two ports:

- `8080` is the mock server port. It will expose the routes you register through the configuration port
- `8081` is the configuration port. It's the port you will use to register new mocks

The configuration server, exposed on the `8081` port exposes the following routes:

| Method | Path       | Headers | Description |
|--------|------------|---------|-------------|
| `POST` | `/mocks`   | `Content-Type: application/x-yaml` (fallback value if nothing is set), or `Content-Type: application/json` | The main route you will use to configure your mock server. It accepts a list of mocks declared either as YAML or JSON |
| `GET`  | `/mocks`   | | Returns the list of registered mocks |
| `POST` | `/reset`   | | Resets the mock server without restarting it |
| `GET`  | `/history` | | Lists the actual requests that have been made to the mock server along with the responses that have been send |
| `GET`  | `/version` | | Shows version information about smocker |