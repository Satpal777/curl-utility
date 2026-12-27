# curl-utility

An Express service that formats Hashnode posts for terminal readers.

## Local setup

Run `npm ci`, configure the environment variables below, then start the service with `node main.js`.

| Variable | Value |
| --- | --- |
| `PORT` | A local port such as `3000` |
| `HASHNODE_GQL_URI` | Hashnode GraphQL endpoint for the publication queries |
| `HOST` | Base URL used to print article commands |
| `HASHNODE_FULL_URL` | Blog base URL used for browser links |

## Read articles

```sh
curl http://127.0.0.1:3000/
curl http://127.0.0.1:3000/example-slug
```

Replace `example-slug` with a slug from the list. The list route requests up to 20 posts. If it returns HTTP 500, check the configured GraphQL endpoint and upstream response before changing the rendering code.
