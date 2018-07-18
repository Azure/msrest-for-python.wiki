This page describes the new feature "pipeline" introduced with msrest 0.6.0, and its integration with Autorest generated code.

# Pipeline

## Overview

Pipeline for Python is a mix of a portage of the [Pipeline package for Go](https://github.com/Azure/azure-pipeline-go) and the [SansIO movement of Python](https://sans-io.readthedocs.io/).

> Important note: the pipeline implementation is designed to be independent of Autorest and could be externalized as new library. Nothing described in this overview is related to Autorest, see chapter 2 for Autorest integration.

For many years, the Python community mostly used [requests](https://github.com/requests/requests/) as the de-facto HTTP standard library. Which means they was no need to actually separate the implementation choices of `requests`, from the actual HTTP spec. We then don't think about doing HTTP requests, but think about calling `requests` to do so (which is not exactly the same thing). This becomes problematic with the async world, where `requests` was not available in `async`, and then [aiohttp](https://aiohttp.readthedocs.io/en/stable/) was the simplest solution. Two libraries, two different API but for one purpose: doing HTTP call.

Like the [h11](https://h11.readthedocs.io/en/latest/) library made a difference between HTTP spec and HTTP implementation but was low level, Pipeline abstract HTTP high level implementation to a common HTTP layer, that does not require to know any deep implementation details. This is a basic example:

```python
from msrest.pipeline import ClientRequest, Pipeline, AsyncPipeline

request = ClientRequest("GET", "http://bing.com")

with Pipeline() as pipeline:
    response = pipeline.run(request)
    assert response.status_code == 200

async with AsyncPipeline() as pipeline:
    response = await pipeline.run(request)
    assert response.status_code == 200
```

The example:
- Created an HTTP request. This is pure HTTP, and we don't need to know how this will be implemented
- Do the request in "sync" approach. By default, the HTTP engine used is `requests`
- Do the *same* request in "async" approach. By default, the HTTP engine used is `aiohttp`
- In both cases, the response is a ClientResponse object.

We use the "pipeline" terminology, because we can use a set of policies to change the request before sending it. Instead of doing a massive complex code to build the final request, we can add a policy that will update the request on the fly:

```python
from msrest.pipeline import ClientRequest, Pipeline,
from msrest.pipeline.universal import UserAgentPolicy

request = ClientRequest("GET", "http://bing.com")
policies = [
    UserAgentPolicy("myusergant")
]

with Pipeline(policies=policies) as pipeline:
    response = pipeline.run(request)
    assert response.status_code == 200
    assert response.request.headers["User-Agent"] == "myuseragent"
```
(some `policies` list works as well in `AsyncPipeline`)

If a policy just modifies or annotate the request based on the HTTP specification, it's then a subclass `SansIOHTTPPolicy` and will work in either `Pipeline` or `AsyncPipeline` context.

Some policies are more complex, like retries strategy, and need to give the control on the HTTP workflow. In the current version, they are subclasses of `HTTPPolicy` or `AsyncHTTPPolicy`, can be used only in one pipeline type. We hope to improve the system in further version to make more and more scenario available natively in `SansIOHTTPPolicy`.

## Basic models

### ClientRequest

A client request contains:
- A HTTP method (GET, PUT, etc.)
- An url
- A headers dict
- Body (attribute `data`)
- An attribute `files`, which is actually a shortcut to define multipart body.

### ClientResponse

A client response contains
- A request attribute, the instance of ClientRequest that created the request
- A status_code, HTTP code
- A headers dist
- A reason, which is the Reason phrase returned by server (Not Found, etc).
- A body method, that return the whole body in bytes.
- A stream_download method that allows to stream the body, instead of loading it in memory
- A raise_for_status method, that will raise if status_code is >= 400

### HTTPPolicy

`HTTPPolicy` is a simple abstract class with an abstract method `send`:

```python
    @abc.abstractmethod
    def send(self, request, **kwargs):
        # type: (ClientRequest, Any) -> ClientResponse
        """Mutate the request..
        """
        return self.next.send(request, **kwargs)
```
- `next` is a read-only attribute that contains a pointer to the next policy or HTTP engine.

### AsyncHTTPPolicy

`AsyncHTTPPolicy` is simply the async version of `HTTPPolicy`:

```python
    @abc.abstractmethod
    async def send(self, request, **kwargs):
        # type: (ClientRequest, Any) -> ClientResponse
        """Mutate the request..
        """
        return await self.next.send(request, **kwargs)
```
- `next` is a read-only attribute that contains a pointer to the next policy or HTTP engine.


### SansIOHTTPPolicy

This is a simple abstract class, that can act before the request is done, or act after. For instance:
- Settings headers in the request
- Serializing a complex model into a body as bytes
- Deserializing a raw bytes response to a complex model
- Logging the request in and the response out

```python
    def prepare(self, request, **kwargs):
        """Is executed before sending the request to next policy.
        """
        pass

    def post_send(self, request, response, **kwargs):
        """Is executed after the request comes back from the policy.
        """
        pass
```

## HTTPEngine

### Generic HTTP configuration

FIXME: describe the set of common HTTP configuration that have been externalized as not implementation specific

### `requests` based engine

FIXME: describe what parameters are only available for this engine for complex scenario

### `aiohttp` based engine

FIXME: describe what parameters are only available for this engine for complex scenario

# Autorest

Autorest is using Pipeline has its HTTP client as of msrest 0.6.0. The default sync Pipeline implementation is as follow:

```python
    def _create_default_pipeline(self):
        # type: () -> Pipeline

        policies = [
            self.config.user_agent_policy,  # UserAgent policy with msrest version
            RequestsPatchSession(),         # Support deprecated operation config at the session level
            self.config.http_logger_policy  # HTTP request/response log
        ]  # type: List[Union[HTTPPolicy, SansIOHTTPPolicy]]
        if self._creds:
            policies.insert(1, RequestsCredentialsPolicy(self._creds))  # Set credentials for requests based session

        return Pipeline(
            policies,
            RequestsHTTPSender(self.config)  # Send HTTP request using requests
        )
```

With an instance of Autorest client in a `client` variable, pipeline can be changed anytime using:
```python
client.config.pipeline = Pipeline(**custom_own_parameters)
```

This implementation is 100% backward compatible with all released SDK in the last two years.