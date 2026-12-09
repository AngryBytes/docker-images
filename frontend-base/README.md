Available as: `angrybytes/frontend-base`

Contains the base Node.js environment for a prebuilt Next.js frontend: Node.js
on Debian slim, with Debian's updates installed and Yarn, without npm. It runs
`yarn start` in `/app` on port 3000, with `NODE_ENV=production`, and checks
that `http://localhost:3000` answers with a status below 400.

An app's image only adds its build:

```dockerfile
FROM angrybytes/frontend-base:24
ADD . /app/
```

`HEALTHCHECK NONE` turns the check off for an app without a page at `/`.
