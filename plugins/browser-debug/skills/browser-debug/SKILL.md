---
name: browser-debug
version: 1.0.0
description: Browser-driven debugging skill that automates login, navigation, screenshots, console error capture, and network failure detection for the Tastytrade web platform. Use when debugging UI issues, investigating visual bugs, verifying page rendering, checking for console errors, inspecting network failures, or any task where you need to visually verify what's happening in the browser. Triggers on phrases like "check the page", "debug in browser", "take a screenshot", "look at the UI", "what does it look like", "inspect the page", "check for errors", "browser debug", or when given a route to investigate. Also use proactively after making UI changes to verify they render correctly.
allowed-tools: mcp__chrome-devtools__navigate_page, mcp__chrome-devtools__list_pages, mcp__chrome-devtools__select_page, mcp__chrome-devtools__new_page, mcp__chrome-devtools__close_page, mcp__chrome-devtools__take_snapshot, mcp__chrome-devtools__take_screenshot, mcp__chrome-devtools__click, mcp__chrome-devtools__fill, mcp__chrome-devtools__fill_form, mcp__chrome-devtools__wait_for, mcp__chrome-devtools__hover, mcp__chrome-devtools__press_key, mcp__chrome-devtools__type_text, mcp__chrome-devtools__drag, mcp__chrome-devtools__evaluate_script, mcp__chrome-devtools__list_console_messages, mcp__chrome-devtools__get_console_message, mcp__chrome-devtools__list_network_requests, mcp__chrome-devtools__get_network_request, mcp__chrome-devtools__emulate, mcp__chrome-devtools__resize_page, mcp__chrome-devtools__upload_file, mcp__chrome-devtools__handle_dialog, mcp__chrome-devtools__take_memory_snapshot, mcp__chrome-devtools__lighthouse_audit, AskUserQuestion, Bash(sleep:*), Bash(mkdir:*), Bash(date:*), Bash(grep:*), Bash(cat:*), Bash(lsof:*), Bash(pkill:*), Bash(rm:*), Bash(echo:*), Read, Write, Glob, Grep
---

# Browser Debug: Automated UI Investigation

Automates the full browser debugging workflow — login, navigate to a target route, capture screenshots, collect console errors, check for network failures, and produce a markdown report with findings.

## Input

The skill accepts two pieces of information:
1. **Route/page** — the URL path to investigate (e.g., `/trading/`, `/dashboard/`, `/manage/`)
2. **Issue description** — what the user is seeing or expects to see (e.g., "the positions table is blank", "button doesn't respond to clicks")

If either is missing, use `AskUserQuestion` to ask.

## Phase 0: Prerequisites Check

Before starting the debug workflow, verify two prerequisites: MCP availability and credentials.

### Step 1: Verify Chrome DevTools MCP

Run `list_pages` as a connectivity check.

- **If it succeeds**: The MCP is available. Proceed to Step 2.
- **If it fails** (tool not found, connection error, or MCP not configured): The `chrome-devtools` MCP server is not set up. Inform the user with the following setup instructions, then **stop execution** — do not proceed without the MCP.

  > The `chrome-devtools` MCP server is required but not configured. To set it up:
  >
  > **Option A — Project settings** (recommended, so the whole team gets it):
  > Add to `.mcp.json` in your project root:
  > ```json
  > {
  >   "mcpServers": {
  >     "chrome-devtools": {
  >       "command": "npx",
  >       "args": ["-y", "@anthropic/chrome-devtools-mcp"]
  >     }
  >   }
  > }
  > ```
  >
  > **Option B — User settings** (just for you):
  > Add to `~/.claude/settings.json` under `"mcpServers"`:
  > ```json
  > {
  >   "mcpServers": {
  >     "chrome-devtools": {
  >       "command": "npx",
  >       "args": ["-y", "@anthropic/chrome-devtools-mcp"]
  >     }
  >   }
  > }
  > ```
  >
  > After adding the config, restart Claude Code (`/quit` then relaunch) and try again.

### Step 2: Resolve Credentials

The skill needs Tastytrade sandbox/dev credentials to log in. Check for them in this order:

1. **Check environment variables**:
   ```
   echo "${TASTYTRADE_USERNAME:-}" "${TASTYTRADE_PASSWORD:-}"
   ```
2. **If both `TASTYTRADE_USERNAME` and `TASTYTRADE_PASSWORD` are set** (non-empty): Use them.
3. **If either is missing**: Use `AskUserQuestion` to prompt the user:
   - Ask for their Tastytrade username
   - Ask for their Tastytrade password
   - Note: these are only used for the current debug session and are not stored

   If the user declines to provide credentials, **stop execution**.

> **Tip for persistent setup**: To avoid being prompted each time, set these environment variables in your shell profile or Claude Code settings:
> ```bash
> export TASTYTRADE_USERNAME="your_username"
> export TASTYTRADE_PASSWORD="your_password"
> ```

Store the resolved username and password for use in Phase 2.

## Phase 1: Determine the Target URL

The dev server port is typically `3000`, but it can differ per branch. Before assuming the port:

1. Find and read the vite config to check the configured port. Use `Glob` to find the config:
   ```
   **/my.tastytrade.com/vite.config.ts
   ```
   If not found, fall back to searching for any vite config with a port:
   ```
   grep -rn "port:" --include="vite.config.ts" . | head -5
   ```
2. Check if a dev server is already running and on which port:
   ```
   lsof -i -P | grep LISTEN | grep node
   ```
3. Construct the full URL: `http://localhost:<port>/<route>`

If no dev server is running, inform the user and suggest they start it with `pnpm dev`.

## Phase 2: Connect to Browser & Login

### Step 1: Connect

Try `list_pages` to check if a browser is already connected.

**If `list_pages` succeeds** (browser already running):
- Use `new_page` with `isolatedContext: "browser-debug"` to open the login URL in an isolated context. This avoids conflicts with existing browser sessions — the isolated context gets its own cookies and storage.

**If `list_pages` fails** (no browser connected):
- This usually means either no browser is running, or a stale Chrome process holds the profile lock. Try to clear it:
  ```
  pkill -f "chrome-devtools-mcp/chrome-profile" 2>/dev/null
  ```
  Then remove the SingletonLock file (location varies by platform — try both):
  ```
  rm -f ~/Library/Caches/chrome-devtools-mcp/chrome-profile/SingletonLock ~/.cache/chrome-devtools-mcp/chrome-profile/SingletonLock 2>/dev/null
  ```
- Then use `navigate_page` to open the login URL, which will launch a fresh browser.
- If `navigate_page` also fails after cleanup, inform the user to manually close any lingering Chrome instances.

### Step 2: Login

The login page is at `http://localhost:<port>` (the root URL serves `login.html`). After connecting, take a `take_snapshot` to verify the login page loaded, then:

1. Use `fill` on the **username** field (id: `username`) with the resolved username from Phase 0
2. Use `fill` on the **password** field (id: `password`) with the resolved password from Phase 0
3. Use `click` on the login submit button
4. Use `wait_for` to confirm login succeeded — wait for text like "Dashboard" or "Trade" (these appear in the post-login navigation bar)

### Step 3: Dismiss Post-Login Modals

After login, the app redirects to `#/dashboard/`. One or more modals may appear that block the page:

- **"Action Required" agreement dialog**: A non-dismissable modal requiring the user to accept updated documents (e.g., Customer Relationship Summary). Look for a checkbox and a "Submit and continue" or "Accept" button. Check the checkbox first, then click the submit/accept button.
- **LandingPagePrompt**: A modal with Accept/Decline buttons. Click **Accept** to proceed.
- **Tour dialogs** (NewAcctMenuTourDialog, NewActivityTourDialog): Dismissable modals with a close button. Click close/dismiss.

Take a `take_snapshot` after login to check for modals. If a dialog overlay is detected, dismiss it before proceeding. If no modal appears, continue. You may need to take another snapshot after dismissing one modal to check for additional ones.

## Phase 3: Navigate to Target Route

The app uses hash-based client-side routing (`svelte-spa-router`). After login, the URL structure is:

```
http://localhost:<port>/app.html#/<route>
```

Key routes:
| Route | Description |
|-------|-------------|
| `/dashboard/` | Main dashboard (default landing after login) |
| `/trading/` | Trading platform (redirects to `/trading/order/chart`) |
| `/manage/` | Account management (redirects to `/manage/summary`) |
| `/tastyfx/trading/` | TastyFX trading |
| `/landing/` | Post-login landing |

1. Use `evaluate_script` to navigate: `window.location.hash = '#/<route>'`
2. Use `wait_for` to confirm the target page has loaded (wait for route-specific text)
3. Allow 2-3 seconds for async data loading (streaming connections, API calls)
4. Take a `take_snapshot` to verify you're on the right page

> **Why `evaluate_script` instead of `navigate_page`?** Using `navigate_page` with a full URL would reload the page entirely and lose the authenticated session. Changing `window.location.hash` triggers client-side routing within the SPA, preserving the session.

## Phase 4: Investigate the Issue

This is where the debugging happens. Run all of these in sequence:

### Step 1: Visual Capture

1. **Full-page screenshot**: Use `take_screenshot` and save to the working directory as `debug-screenshot-1.png`
2. **DOM snapshot**: Use `take_snapshot` to capture the accessibility tree — this reveals the actual component structure and text content
3. If the page has multiple states (e.g., before/after dismissing a modal), take additional screenshots with descriptive names like `debug-screenshot-modal.png`, `debug-screenshot-after-dismiss.png`

### Step 2: Console Errors

1. Use `list_console_messages` to get all console output
2. Filter for `error` and `warning` level messages
3. For each error, use `get_console_message` to get the full stack trace and details
4. Note: Some common non-critical warnings to be aware of:

   **Login page (`login.html`) errors**:
   - `WebSocket connection to 'ws://localhost:XXXX' failed: net::ERR_CONNECTION_REFUSED` + `[vite] failed to connect to websocket` — Vite HMR port mismatch. The dev server port (e.g., 3001) doesn't match the HMR WebSocket port in the vite config. Dev-only issue — no hot reload, but page renders fine.
   - `Pendo script not loaded - make sure script is in app.html` — Pendo analytics is only included in `app.html`, not `login.html`. The `init-app.js` module tries to initialize it anyway. Non-blocking.
   - `[LaunchDarkly] The waitForInitialization function was called without a timeout specified.` — Missing timeout parameter on the SDK call. Non-blocking warning.
   - `Uncaught (in promise)` with no stack — often the Pendo promise rejection bubbling up on the login page.

   **Post-login app (`app.html`) errors**:
   - `"Closest session not found. Please check sessions provider."` — DXCharts timezone/session config
   - `"No timezone found for America/Chicago"` — DXCharts missing timezone data
   - `lifecycle_double_unmount` — Svelte component lifecycle race condition
   - YouTube `net::ERR_ABORTED` — benign telemetry from dashboard video embed

### Step 3: Network Failures

1. Use `list_network_requests` to get all network activity
2. Look for requests with status codes >= 400 (client errors) or >= 500 (server errors)
3. Look for failed/aborted requests (but ignore YouTube `net::ERR_ABORTED` — those are benign)
4. For each failure, use `get_network_request` to capture the full request/response details (URL, method, status, response body)
5. Also check for **excessive duplicate API calls** — if the same endpoint is called 3+ times, note it as a performance concern. Common offenders:
   - `/customers/me/supporting-document-verifications` (can be called 6-10x)
   - `/customers/me/forex-trading-requests` (can be called 4-7x)
   - `/customers/me` (can be called 3-5x)

### Step 4: Targeted Investigation

Based on the user's issue description, perform additional investigation:

- **Element not visible**: Use `take_snapshot` and search for the element. Check if it exists in DOM but is hidden, or missing entirely.
- **Element not interactive**: Use `evaluate_script` to check computed styles, disabled attributes, or pointer-events.
- **Data not loading**: Cross-reference network requests with the expected API calls. Check for 401 errors that might indicate session invalidation.
- **Visual glitch**: Take additional screenshots at different viewport sizes using `resize_page`.
- **Slow loading**: Count total network requests and look for duplicate API calls. Use `evaluate_script` to get performance timing: `JSON.stringify(performance.timing)`.

If the issue is clear from the initial captures, skip unnecessary investigation. If it's not immediately obvious, dig deeper with `evaluate_script` to inspect specific DOM state.

## Phase 5: Generate Report

Create a markdown report at `./debug-report.md` in the current working directory with the following structure:

```markdown
# Browser Debug Report

**Route**: <target route>
**Issue**: <user's issue description>
**Date**: <timestamp>
**URL**: <full URL tested>

## Screenshots

![Initial page state](debug-screenshot-1.png)
<!-- Add more screenshots as needed with descriptive captions -->

## Console Errors

| # | Level | Message | Source |
|---|-------|---------|--------|
<!-- Table of errors/warnings with index, level, truncated message, and source file:line -->
<!-- Follow the table with ### Error Details expanding each with context and root cause -->
<!-- If no errors: "No console errors detected." -->

## Network Failures

<!-- List each failed request: method, URL, status code, response -->
<!-- If no failures: "No network failures detected." -->
<!-- Include a duplicate API calls table if excessive duplicates found -->

## DOM State

<!-- Key observations from the accessibility tree snapshot -->
<!-- Relevant elements present/missing, their states -->

## Findings

<!-- Your analysis: what's causing the issue based on the evidence -->
<!-- Be specific — reference the exact errors, missing elements, or failed requests -->

## Suggested Fix

<!-- If the root cause is clear, suggest what to change and where -->
<!-- Reference specific files/components when possible -->
```

**Important**: Always use this exact file name (`debug-report.md`) and these exact section headings. This ensures reports are consistent and machine-parseable across debugging sessions. Save screenshots with the `debug-screenshot-` prefix.

## Phase 6: Cleanup

After generating the report, close the isolated browser context to free resources:
- Use `close_page` on the page you opened
- Do NOT close the entire browser — other sessions may be using it

## Tips

- **Prefer `take_snapshot` over screenshots for debugging logic** — the accessibility tree shows component structure, text content, and ARIA states that screenshots can't reveal. Use screenshots for visual issues (layout, styling, z-index).
- **Check the snapshot for modals before clicking** — modals overlay the page and intercept clicks. Always dismiss modals before trying to interact with underlying elements. The "Action Required" agreement dialog is the most common blocker.
- **Network timing matters** — if data isn't loading, check whether the API request was even made. A missing request suggests the code never initiated the fetch, while a failed request points to API/auth issues.
- **Use `evaluate_script` liberally** — it's your most powerful inspection tool. You can query the DOM, check Svelte component state, read localStorage/sessionStorage, and inspect network caches.
- **Session invalidation errors** — a 401 response followed by `InvalidSessionError` usually means the streaming/WebSocket session failed while REST continues working. This is a known pattern in the hybrid REST+streaming initialization flow.
- **The `/manage/summary` page doesn't show balances** — unlike the trading page, the manage summary shows account status, documents, and referrals but not Net Liq or positions. This is by design, not missing data.
