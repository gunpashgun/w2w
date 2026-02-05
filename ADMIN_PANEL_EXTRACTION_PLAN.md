# Web2Wave Admin Panel Reverse Engineering Plan

## Objective
Extract backend architecture, API patterns, and data schemas from the web2wave admin panel to complete our understanding of the platform.

---

## Critical Assessment: Chrome DevTools MCP Utility

### Do We Need It?
**YES, but selectively.** The three killer tools are:

| Tool | Value | Why |
|------|-------|-----|
| `list_network_requests` + `get_network_request` | 🔴 CRITICAL | Captures ALL API calls with full request/response bodies - this is our primary data source |
| `evaluate_script` | 🔴 CRITICAL | Direct access to `window.quiz`, `window.paywall`, and any global state the admin exposes |
| `take_snapshot` | 🟡 USEFUL | Maps UI structure, but we can also just look at the page |

### What We DON'T Need
- `click`, `fill`, `hover` - You can do this manually faster
- `take_screenshot` - Visual, not data
- `performance_*` - Not relevant to schema extraction
- `emulate` - Not relevant
- `drag` - Not relevant

### Optimized Strategy
**You drive the UI manually. I capture the data.**

This is faster than me automating clicks because:
1. You know where to navigate
2. Manual interaction is instant
3. I focus purely on data extraction from network/console/JS

---

## Streamlined Execution Plan

### Step 0: Setup (Once)
```
1. Open admin panel in Chrome, login
2. Open DevTools → Network tab → Enable "Preserve log"
3. Tell me the tab ID (I'll run mcp__chrome-devtools__list_pages)
```

---

### Execution Loop (Repeat for each action)
```
You: "I'm on the quiz list page" / "I just clicked Create Quiz" / etc.
Me:  1. list_network_requests (filter: xhr/fetch) → find new API calls
     2. get_network_request (for each relevant call) → extract full payload
     3. evaluate_script → grab any relevant window.* objects
     4. Report findings, ask you to proceed
```

---

## Phase 1: Quiz Schema Extraction (PRIORITY)

### You Do:
1. Navigate to quiz list
2. Click "Create New Quiz" (or equivalent)
3. Open the quiz editor
4. Tell me when you're there

### I Extract:
```javascript
// Network: Quiz creation/load endpoints
GET/POST /api/quiz/* → full quiz object schema

// JavaScript: Global quiz state
evaluate_script: () => JSON.stringify(window.quiz || window.quizData || window.__INITIAL_STATE__)
```

### Then You:
1. Add a few different block types (title, options, button)
2. Configure skip conditions if visible
3. Save the quiz
4. Tell me after each action

### I Extract:
- Each save request payload = complete schema evolution
- Block type schemas as they're added

---

## Phase 2: Paywall + Downsell Schema (PRIORITY)

### You Do:
1. Navigate to paywall list
2. Create or open a paywall
3. Look for popup configuration
4. Find where `onclose` is set (this is the downsell trigger!)

### I Extract:
```javascript
// Network: Paywall endpoints
GET/POST /api/paywall/* → full paywall object schema

// JavaScript: Paywall state with popups
evaluate_script: () => JSON.stringify({
  paywall: window.paywall,
  popups: window.popups,
  paywallContent: window.paywallContent
})
```

### Critical Question to Answer:
**How is popup.onclose configured in the UI?**
- Dropdown selecting another popup?
- Text field with popup ID?
- Hidden/advanced setting?

---

## Phase 3: Payment/Products (IMPORTANT)

### You Do:
1. Navigate to payment settings or products section
2. Look at how Stripe is connected
3. View/create a product and price

### I Extract:
- Product/price API schemas
- How prices link to Stripe Price IDs
- Payment provider configuration structure

---

## Phase 4: Bonus Extractions (IF TIME)

### Auth/Session
```javascript
evaluate_script: () => ({
  localStorage: {...localStorage},
  sessionStorage: {...sessionStorage},
  cookies: document.cookie
})
```

### Any Global Config
```javascript
evaluate_script: () => {
  // Find all interesting globals
  const interesting = {};
  for (const key of Object.keys(window)) {
    if (key.includes('config') || key.includes('state') ||
        key.includes('data') || key.includes('api')) {
      try { interesting[key] = window[key]; } catch(e) {}
    }
  }
  return JSON.stringify(interesting);
}
```

---

## Output: What We'll Produce

After the session:
1. **Complete Quiz JSON schema** with all fields (not just frontend-visible ones)
2. **Complete Paywall JSON schema** including popup.onclose configuration
3. **API Endpoints list** with request/response examples
4. **Updated WEB2WAVE_ARCHITECTURE.md** with backend sections

---

## Key Questions to Answer

| Question | How to Find Out |
|----------|-----------------|
| Is quiz JSON stored as blob or normalized? | Watch if saving one screen updates whole quiz or just that screen |
| How is popup.onclose configured? | Look at paywall editor UI for popup settings |
| How do prices link to paywalls? | Check product/price creation flow |
| What's the versioning model? | Look for version controls in quiz editor |

---

## Summary: Our Approach

```
┌─────────────────────────────────────────────────────────┐
│  YOU: Manual navigation (fast, knows where to go)       │
├─────────────────────────────────────────────────────────┤
│  ME: Data extraction via 3 tools:                       │
│      • list_network_requests → find API calls           │
│      • get_network_request  → get full payloads         │
│      • evaluate_script      → extract JS globals        │
└─────────────────────────────────────────────────────────┘
```

**This is a collaborative extraction, not automation.**
