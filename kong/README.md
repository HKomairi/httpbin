# Kong in front of httpbin

Runs httpbin behind [Kong Gateway](https://docs.konghq.com/gateway/latest/) in DB-less mode.
The routing lives in `kong.yml`: every request under `/httpbin` goes to httpbin, with the `/httpbin` prefix removed.
Requests must carry an API key (the `key-auth` plugin); Kong strips the key before forwarding.

## Run

From the repository root:

```sh
docker compose -f kong/docker-compose.yml up --build
```

## Try it

Send the key in the `apikey` header or as a `?apikey=` query parameter:

```sh
curl -H 'apikey: alice-secret-key' http://localhost:8000/httpbin/get
curl -X POST -H 'apikey: bob-secret-key' http://localhost:8000/httpbin/post -d 'hello=kong'
curl 'http://localhost:8000/httpbin/status/418?apikey=ci-pipeline-secret-key'
curl -i http://localhost:8000/httpbin/get   # no key: 401
```

## Consumers

| Consumer      | API key                  |
|---------------|--------------------------|
| `alice`       | `alice-secret-key`       |
| `bob`         | `bob-secret-key`         |
| `ci-pipeline` | `ci-pipeline-secret-key` |

These are demo keys for local use. Change them in `kong.yml` before running this anywhere shared.
Kong tells httpbin who called by adding `X-Consumer-Username` and `X-Consumer-Custom-ID` headers, which you can see in `/httpbin/headers`.

To add a consumer, add an entry under `consumers:` in `kong.yml` and reload.

Kong's Admin API is on http://localhost:8001 (for example `curl localhost:8001/services`).

## Change the configuration

Edit `kong.yml`, then reload Kong without restarting:

```sh
docker compose -f kong/docker-compose.yml exec kong kong reload
```

To check the file first: `deck file validate kong/kong.yml`.
