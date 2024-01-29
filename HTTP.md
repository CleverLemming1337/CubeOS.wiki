The `HTTP` command can do simple http requests.
This command is available since version `1.7.4`.
Usage: `HTTP method url [body]`
- `method`: The HTTP method. Currently available: `GET`, `POST`, `PUT`, `DELETE`
- `url`: The url for the request
- `body`: Optional. The request body.

This command is no whole HTTP client. It‘s currently not possible to set headers.