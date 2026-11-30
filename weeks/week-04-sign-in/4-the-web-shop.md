# Part 4: The web shop

[Week 4](README.md) › Part 4 of 5

**In this part:** Run the shop's web page, sign in the way real customers do, and watch the token travel from the browser to orders.

---

## 8. Add the web shop

The web team has built the shop's page. It's tiny: one HTML page and some JavaScript, served by **nginx** (a popular web server) in its own container. You don't need to change it, but it's worth reading: `app.js` is commented step by step.

Copy `weeks/week-04-sign-in/code/web` into your `services` folder, so you have `services/web`. Then add it to `compose.yaml`, under `services:`:
```yaml
  web:
    build: services/web
    ports:
      - "3000:80"
```
nginx listens on port 80 inside its container; you'll open it on port **3000** on your laptop. (Keycloak already knows `http://localhost:3000` is the shop: it's in `shop-realm.json`, under `shop-app`.)

```
docker compose up -d --build
```

---

## 9. Sign in, like a customer

Open **http://localhost:3000**. You'll see the products, and a **Sign in** button.

1. Click **Sign in**. You're sent to **Keycloak's** login page: look at the address bar, it's `localhost:8080` now. The shop never sees your password.
2. Sign in as **asha**, password **asha-password**.
3. You're sent back to the shop, signed in as **asha (customer)**.
4. Place an order. It appears under **My orders**.
5. **Sign out**, sign in as **ravi** (`ravi-password`), and order something: Ravi only sees **his** orders.
6. Sign out, and sign in as **meera** (`meera-password`). There's no order form (staff don't buy), and the table says **Every order (staff view)**.

### What just happened

```mermaid
sequenceDiagram
  participant B as Browser (web shop)
  participant K as Keycloak
  participant O as orders
  B->>K: 1. Sign in, please (and here's a secret challenge)
  K->>B: 2. Login page: user types the password, here, on Keycloak
  K->>B: 3. Back to the shop, with a one-time code
  B->>K: 4. Swap this code for tokens (proving the challenge)
  K->>B: 5. Tokens
  B->>O: 6. GET /orders, Authorization: Bearer token
  O->>B: 7. Asha's orders
```
This is the **authorization code flow** of OpenID Connect: how almost every "Sign in" button on the web works. Two extra safety features in it:
- **PKCE** (steps 1 and 4): the browser makes a one-time secret at the start, and must prove it at the end. Someone who steals the code on its way back can't use it. ([PKCE, at oauth.net](https://oauth.net/2/pkce/))
- **CORS**: the shop (`localhost:3000`) and orders (`localhost:8000`) are different addresses, and browsers only let a page call a different address if that address agrees. Orders agrees for the shop, and only the shop: that's the CORS line you saw in Part 3. ([CORS, on MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS))

### See the token travel

Sign in as asha again, then open the browser's **developer tools** (press **F12**), and the **Network** tab. Refresh the page. Click the request called **orders**, and look at its **Request Headers**:
```text
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
```
The same kind of header you sent with curl. The browser is just another client of the orders API.

### Commit, and open the pull request

```
git add services/web compose.yaml
git commit -m "Add the web shop"
git push -u origin customers-sign-in
```
Open the pull request. CI runs every service's tests, including the new orders tests. When it's green, merge it. Then on your laptop: `git checkout main` and `git pull`.

---

✅ **Part 4 done.** Next: **[Part 5: The week's incidents](5-incidents.md)** →
