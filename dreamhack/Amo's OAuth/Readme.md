# Amo's OAuth

**Category:** Web Exploit  

**Exploit Chain:** Bot Phishing → Credential Theft → Authorization Code Generation → Undefined State Bypass → Get Flag

## Analysis

### Auth Server

- **`POST /authorize`**
  - Receives: `response_type`, `client_id`, `redirect_uri`, `username`, `password`
  - Checks that `response_type === "code"`
  - Calls `validateClient()` — `redirect_uri` hostname must `endsWith(".dreamhack.games")` or `endsWith("client-app")`
  - Authenticates the supplied credentials
  - On success: generates a one-time `code` (valid for 5 minutes) and redirects to  
    `{redirect_uri}?code=...&state=...`

- **`POST /token`**
  - Receives: `code`, `redirect_uri`, `client_id`, `client_secret`
  - Validates that the code exists and has not expired
  - Checks `client_id` + `client_secret`
  - Returns a JWT access token (`sub` = user id)

### Bot

- **`POST /report`**
  - Accepts any URL starting with `http://` or `https://`
  - Spawns a headless browser and visits the URL
  - Waits for `form[action="/authorize"]`
  - Fills `input[name="username"]` and `input[name="password"]` with the real admin credentials
  - Submits the form

The bot is completely blind — it will fill and submit any form matching that selector.

### Resource Server

- Not reachable from the public internet
- Decodes the JWT from the `Authorization` header
- If `user.sub === "admin"` → returns the flag

### Client App

- Allows anyone to set two global variables: `authServerUrl` and `clientAppUrl`
- **`/callback`**
  - Requires a `code` query parameter
  - Compares `req.query.state` with `req.session.state`
  - **Critical bug:** If the session has never set a `state` and the query string contains no `state`, both values are `undefined`.  
    `undefined !== undefined` → `false` → state check is bypassed
  - Exchanges the code for tokens and stores them in the session
- **`/call-api`**
  - Uses the session token to call the resource server and displays the response

## Exploit

1. **Bot Phishing**  
   Host a simple page containing a form that matches the bot’s selector:
   ```html
   <form method="POST" action="/authorize">
     <input name="username">
     <input name="password" type="password">
     <button type="submit">Continue</button>
   </form>
   ```
   Report the URL to the bot. Because `action="/authorize"` is relative, the bot posts the real admin credentials directly to your server. You now own the admin account.

2. **Generate a valid authorization code**  
   Using the stolen credentials, `POST` to the real `/authorize` endpoint with a valid `redirect_uri` (must pass `validateClient`). Capture the issued `code`.

3. **Undefined State Bypass**  
   Hit the client-app’s `/callback?code=...` in a fresh session (no prior visit to `/login`).  
   Do **not** include a `state` parameter.  
   Both sides of the comparison are `undefined` → check is skipped → admin tokens are stored in your session.

4. **Get the flag**  
   Visit `/call-api`. The resource server sees `sub === "admin"` and returns the flag.

---
