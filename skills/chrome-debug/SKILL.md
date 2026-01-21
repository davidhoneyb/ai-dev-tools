---
name: chrome-debug
description: Test and debug the HoneyBook app in Chrome using Chrome DevTools MCP tools. Use when the user wants to visually test, debug, inspect, or verify something in the browser. Triggers on phrases like "test in browser", "check in chrome", "debug in browser", "verify the UI", "see in the app", "check on localhost", "test on production", "check in prod". Handles login automatically and provides screenshots, console errors, and network request analysis.
---

# Chrome Debug

Test and debug HoneyBook in Chrome using DevTools MCP tools.

## Workflow

### Step 1: Check for Existing Chrome Tab

First, check if Chrome already has a tab open:
```
mcp__chrome-devtools__list_pages
```

**If a relevant tab exists** (URL contains `localhost:7100` for local or `app.honeybook.com` for production):
- Select it: `mcp__chrome-devtools__select_page with pageIdx: <index>, bringToFront: true`
- Skip to Step 4 (Handle Login)

**If no relevant tab exists**, open a new one:

### Step 2: Open the App

**Local development (default):**
```
mcp__chrome-devtools__new_page with url: "http://localhost:7100/app/"
```

**Production (when user says "production", "prod", "live", or "app.honeybook.com"):**
```
mcp__chrome-devtools__new_page with url: "https://app.honeybook.com"
```

### Step 3: Maximize Window

Immediately resize to full screen for consistent testing:
```
mcp__chrome-devtools__resize_page with width: 1920, height: 1080
```

### Step 4: Handle Login

Take a snapshot to check current state:
```
mcp__chrome-devtools__take_snapshot
```

Check if redirected to login page by examining the URL in the snapshot or page list. If URL contains `/login`:

1. Fill the login form:
```
mcp__chrome-devtools__fill_form with elements:
  - uid: <email-field-uid>, value: "d3yfmcdzsp8ciqpv@demo.com"
  - uid: <password-field-uid>, value: "1234"
```

2. Click the login/submit button:
```
mcp__chrome-devtools__click with uid: <submit-button-uid>
```

3. Wait for navigation to complete by waiting for an element that appears after login (e.g., the main app navigation or dashboard content).

### Step 5: Navigate to Target (if needed)

If the user's request requires navigating to a specific page:
```
mcp__chrome-devtools__navigate_page with type: "url", url: "<target-url>"
```

Or click on navigation elements using their uid from the snapshot.

### Step 6: Execute User's Instructions

Follow the specific instructions provided in the skill arguments. Common operations:

**Take a snapshot to see current state:**
```
mcp__chrome-devtools__take_snapshot
```

**Click on elements:**
```
mcp__chrome-devtools__click with uid: <element-uid>
```

**Fill inputs:**
```
mcp__chrome-devtools__fill with uid: <input-uid>, value: "<text>"
```

**Wait for specific content:**
```
mcp__chrome-devtools__wait_for with text: "<expected-text>"
```

## Console Error Analysis

Check console for errors related to the current task:

```
mcp__chrome-devtools__list_console_messages with types: ["error", "warn"]
```

**Error Categorization:**

When reporting console errors, categorize them:

1. **React Errors** - Component errors, hook violations, key warnings
   - Look for: "React", "Warning:", "Each child", "Invalid hook"

2. **Network Errors** - Failed API calls, CORS issues
   - Look for: "Failed to fetch", "NetworkError", "CORS", "404", "500"

3. **App Errors** - Business logic errors, runtime exceptions
   - Look for: "Error:", "TypeError:", "ReferenceError:", stack traces

**Important:** Only report errors that are relevant to the current debugging task. Ignore unrelated warnings unless the user explicitly asks for all errors.

## Network Request Analysis

For API debugging, filter requests to show only relevant API calls:

```
mcp__chrome-devtools__list_network_requests with resourceTypes: ["fetch", "xhr"]
```

Then inspect specific requests:
```
mcp__chrome-devtools__get_network_request with reqid: <request-id>
```

**Filtering tip:** When analyzing API issues, look for requests containing "api/v2" in the URL. These are the primary HoneyBook API endpoints.

## Reporting Format

When reporting findings, use this structure:

```markdown
## Browser Test Results

**Environment:** Local / Production
**URL:** <current-url>

### What I Found
<description of observations>

### Relevant Errors (if any)
| Type | Message | Source |
|------|---------|--------|
| React/Network/App | <error message> | <file:line if available> |

### API Requests (if relevant)
| Endpoint | Status | Response |
|----------|--------|----------|
| /api/v2/... | 200/400/500 | <summary> |
```

## Tips

- Use `take_snapshot` frequently to see current page state and element uids
- After any click or navigation, wait for the page to stabilize before taking screenshots
- If an element is not visible, try scrolling or hovering first
- For dynamic content, use `wait_for` with expected text before capturing
