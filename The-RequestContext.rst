Every API or utility function call in the SDK requires a RequestContext object as a parameter.  The RequestContext is a class that holds the default configuration values used to make Canvas API requests.  The two required values for setting up a RequestContext are: 1) an OAuth String token (obtained from a given Canvas instance), and 2) the base API url for the Canvas instance calls are to be made against - this url will typically end in /api.  Once the SDK is installed, setting up a RequestContext can be as simple as:

.. code:: python

    from canvas_sdk import RequestContext

    oauth_token = 'secret-token'
    base_api_url = 'https://my.canvas.instance/api'

    rc = RequestContext(oauth_token, base_api_url)

Optional Parameters
~~~~~~~~~~~~~~~~~~~

There are a number of optional context parameters for the API requests made using the RequestContext.  To get the full list of options for the RequestContext class, you'll want to refer to the [main](Home) wiki page for instructions on how to generate the documentation for the SDK and then review the options in the associated doc.  Below is an example where the timeout value for HTTP requests is set, as well as a default per_page value for API methods that return a list of data:

.. code:: python

    from canvas_sdk import RequestContext

    oauth_token = 'secret-token'
    base_api_url = 'https://my.canvas.instance/api'
    timeout = 60  # Seconds a request will wait for a response
    per_page = 40  # API calls with a "per_page" optional parameter will default to this

    rc = RequestContext(oauth_token, base_api_url, timeout=timeout, per_page=per_page)

Initializing from a dictionary
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

It may be convenient to store a set of configuration values for the RequestContext in a dictionary and use it for initialization.  The below example uses a dictionary of SDK default values that is stored in a config module to initialize a context.

.. code:: python

    # config.py

    SDK_DEFAULTS = {
        'auth_token': 'my-secret-token',
        'base_api_url': 'https://my.canvas.instance/api',
        'timeout': 60,
        'per_page': 40,
        'max_retries': 5,
        ...
    }

.. code-block:: python
    from canvas_sdk import RequestContext
    from . import config

    rc = RequestContext(**config.SDK_DEFAULTS)
