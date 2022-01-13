# Improvements

## Security

* Enable CORS
* Gate using API key and resource limits
* Inject secrets on runtime in hosting environment (not through Docker image)
* Access secrets when needed and don't hold in memory

## Scalability

* Circuit breaker on HttpClient -- Could also move auth logic here
* Mongo clustering
* Multiple instances (k8s)

## Error Handling

* Parsing RedSky response (error codes, malformed JSON, etc)
* Handle unhandled exceptions to not pass back stacktraces

## Testing

* Unit test service logic
* Functional and load testing (k8s, Gatling, or similar)