# Fastapi & Open Policy Agent

## Table of Contents

- [Setup FastAPI app with Authentication and Authorization](#dev-setup)
  - [Setup the App](#dev-setup-app)
  - [Setup Keycloak & OPA](#dev-setup-docker)
  - [Configure Keycloak](#dev-setup-keycloak)

<a name="dev-setup"/>
## Setup FastAPI app with Authentication and Authorization

This setup includes a local setup incl. a minimal FastAPI app with
Authentication using Keycloak and Authorization using Open Policy Agent.

<a name="dev-setup-app"/>
### Setup the App

Create a new FastAPI app in `app.py`.

Install these packages:
- `uvicorn` to serve the app.
- `fastapi` the web framework.
- `fastapi-opa` the extension as a authentication/authorization middleware.

```py
# app.py

from typing import Dict

from fastapi import FastAPI

from fastapi_opa import OPAConfig
from fastapi_opa import OPAMiddleware
from fastapi_opa.auth import OIDCAuthentication
from fastapi_opa.auth import OIDCConfig

opa_host = "http://localhost:8181"
oidc_config = OIDCConfig(
    host="http://localhost:8080",
    realm="example-realm",
    app_uri="http://localhost:4000",
    client_id="example-client",
    client_secret="bbb4857c-21ba-44a3-8843-1364984a36906",
)
oidc_auth = OIDCAuthentication(oidc_config)
opa_config = OPAConfig(authentication=oidc_auth, opa_host=opa_host)

app = FastAPI()
app.add_middleware(OPAMiddleware, config=opa_config)

@app.get("/finance/salary/{name}")
async def salary(name: str) -> Dict:
    return {"msg": "success", "name": name}
```

The `opa_host` refers to the OPA instance we are going to set up.
It will be used to send a query (JSON string) which is evaluated by OPAs policies.

The `oidc_config` is used to connect to Keycloak.
To authenticate the user with Keycloak as a broker it is necessary to configure Keycloak first
since a trust bond has to be established between the two services.

You should be able to run the app now on port 4000 using:

```bash
uvicorn app:app --port 4000
```

If you now visit [localhost:4000](http://localhost:4000/) you should be redirected to
the id-broker configured on port 8080 (which is not set up yet).

<a name="dev-setup-docker"/>
### Setup Keycloak & OPA

For this local setup, [docker-compose](https://docs.docker.com/compose/install/) is used.
The Keycloak admin user can be configured using the environment variables `KEYCLOAK_USER` and `KEYCLOAK_PASSWORD`.
Keycloak is configured to run on port 8080.

OPA is loading the `auth.rego` policy in the `policy` directory on start.
The OPA instance is configured to run on port 8181.

```yml
# docker-compose.yml

version: '2'
services:
  keycloak:
    image: jboss/keycloak:latest
    ports:
      - 8080:8080
    environment:
      - KEYCLOAK_USER=admin
      - KEYCLOAK_PASSWORD=admin
  opa:
    image: openpolicyagent/opa:latest
    ports:
      - 8181:8181
    command:
      - "run"
      - "--server"
      - "--log-level=debug"
      - "/policy/auth.rego"
    volumes:
      - ./policy:/policy
```

Let's add a simple policy now (mostly equals to [this OPA guide](https://www.openpolicyagent.org/docs/v0.11.0/http-api-authorization/)):

```
# policy/auth.rego

package httpapi.authz

# bob is alice's manager, and betty is charlie's.
subordinates = {"alice": [], "charlie": [], "bob": ["alice"], "betty": ["charlie"]}

# HTTP API request
import input

default allow = false

# Allow users to get their own salaries.
allow {
  some username
  input.request_method == "GET"
  input.request_path = ["finance", "salary", username]
  input.user == username
}

# Allow managers to get their subordinates' salaries.
allow {
  some username
  input.request_method == "GET"
  input.request_path = ["finance", "salary", username]
  subordinates[input.user][_] == username
}
```

Your project should now look like this:

```bash
.
├── main.py
├── docker-compose.yml
└── policy
    └── auth.rego
```

OPA and Keycloak can now be started with:

```bash
docker-compose up [-d]
```

You can now visit the admin panel from Keycloak ([http://localhost:8080/auth/](http://localhost:8080/auth/))
and OPA provides you with a playground ([http://localhost:8181/](http://localhost:8181/)).

<a name="dev-setup-keycloak"/>
### Configure Keycloak

To get started Keycloak has to be configured and some users are needed for the test environment.

**Create new realm**

On the top left (saying `master`) you can add a new realm. Let´s call it `example-realm`
(must match the `realm` in the OIDC config of the app).

**Create new client**

Let´s call the client `example-client` (also match with your app config) and select `openid-connect` as a Client Protocol.

TODO