# Cookie-based Sessions with Express

A login flow that keeps the user signed in with a **cookie**:

1. `POST /login` checks the form (a demo user), sets a `user` cookie and redirects to `/private`.
2. `GET /private` reads the cookie with `cookie-parser`. With the cookie it greets the user, and without it it redirects to the login page.

I stepped through the request handling in the VS Code debugger (breakpoints, the call stack, `req.body` and `req.cookies`) and watched the cookie appear in Chrome DevTools → Application → Cookies.

```bash
npm install
node app.js        # http://localhost:8080
```

> This is a classroom exercise. A real app would sign the cookie and set `httpOnly`, `secure` and `sameSite`, or use a server-side session.

Screenshots are in [`proof/`](proof).
