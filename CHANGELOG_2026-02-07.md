# Web2Wave Admin Panel — Findings 2026-02-07

## Session Summary

Reverse engineering session via Chrome DevTools MCP. User navigated admin panel manually, I captured data from network requests, JS globals, and DOM.

---

## 1. Analytics Dashboard (Section 25)

**Endpoint**: `POST /cabinet/analytics/quiz/get-graphs`

Single endpoint, 8 parallel calls via `functions[]` parameter:

| Function | Returns |
|----------|---------|
| `getPeriodStats` | Full funnel: users → quiz_started → paywall_views → initiate_checkouts → payment_initiated → subscriptions + conversion rates, ARPU, ARPPU |
| `getPreviousPeriodStats` | Same schema, previous period for comparison |
| `totalPeriodRevenue` | invoices_count + total_revenue_period |
| `subscriptionsByDay` | Chart.js format (labels + datasets) |
| `subscriptionsByPriceId` | Per-price breakdown with LTV/LT |
| `subscriptionsByCountry` | Geographic breakdown |
| `subscriptionsByStatus` | Status distribution (active/canceled/trial etc) |
| `getPlatformAverageStats` | Platform-wide benchmarks for comparison |

**Other endpoints**:
- `GET /cabinet/analytics/check-subscription-level` — returns subscription tier, Amplitude API key, access flag
- `POST /cabinet/analytics/project-timezone` — returns timezone HTML + string

**18 filter parameters** discovered: project_id, payment_system, quiz_id, quiz_version[], paywall_id, paywall_version[], utm_source/medium/campaign/content/term[], user_country_code, user_platform, experiment_id, experiment_variant, user_property, user_property_value, use_old_analytics

**Two attribution models**: New (fixed UTM per event, default) vs Old (mutable user property UTMs).

---

## 2. Quiz Creation Form (Section 26)

**URL**: `/cabinet/quizzes/create`

**33 form fields** extracted with exact HTML names:
- Basic: project_id, url, tags, language (41 languages), countries, source_quiz_id, auto_languages, name, paywall_id, templates_version
- Logo: `settings[upload_logo]`, `settings[logo_style]`
- Analytics pixels: `analytics[meta_pixel_id]`, `analytics[meta_pixel_access_token]`, `analytics[tiktok_pixel_id]`, `analytics[snapchat_pixel_id]` + access tokens
- Custom code: `custom_js[on_before_submit]`, `custom_js[on_load]`, html_to_head
- OG tags: `og[title]`, `og[description]`, `og[image]`
- Settings: no_cookie, favicon, custom_json_config

**Custom JSON Config** — 5 built-in properties:
- PREFILL_ANSWERS (Boolean)
- SCREENS_SPEED (Number, default 100)
- AUDIO (String)
- PROGRESS_BAR_CIRCLES (Number)
- SCROLL_TOP (Boolean)

**CSS Variables Object** — ~800+ CSS custom properties covering every block type, pattern: `--type-{block-type}-{element}-{css-property}`

---

## 3. Complete Block Type Catalog (Section 6 update + Section 27)

### What changed

Previously documented ~70 block types with many incorrect JSON type names. Now:

**92 block types** confirmed from `window.availableBlockProperties`.

### Incorrect mappings fixed

| Old (wrong) | Correct JSON type |
|-------------|-------------------|
| `graph-2` | `graph-new` |
| `typing-hint` | `answer-hint` |
| `checkbox` | `required-checkbox` |
| `tinder-like` | `liking` |
| `geo-location-select` | `city` |
| `translations-switcher` | `translations` |
| `dimension-input` | `height` |
| `rate` | `options-evaluation` |
| `slider-image-text` | `auto-swiper` |
| `button-update-subscription` | `update-subscription-button` |
| `user-subscription-cancel-button` | `cancel-subscription-button` |
| `trial-price-selector` | `paywall-selector` |
| `download-app-email-btn` | `send-download-link` |

### New blocks documented with full default JSON schemas

**Interactive**:
- `scratch-discount` — scratch-off card with image/color surface, reveal text, on_end action
- `signature` — canvas signature capture, stores as user property
- `spin-wheel` — 6 segments, predetermined winner, spin button, on_end action

**Input**:
- `liking` — tinder-style swipe with left/right images and text
- `required-checkbox` — checkbox with name, required, default state
- `translations` — language switcher (autocomplete or single choice)
- `file-upload` — file upload with URL endpoint, callback JS, accept types
- `range-4-variants` — 4-option range with custom colors
- `text-range-slider` — text-only range slider with start/end content

**Layout**:
- `container` — nested block container with 1-4 columns, spacing, width. Cannot change type once created.
- `toggle` — switch with label, name, default state, JS callback

**Graphs**:
- `graph` (v1) — 1-2 lines + optional wavy, direction up/down, 3-color gradients
- `graph-new` (v2) — up to 4 directional lines + wavy, more flexible `set_lines` config

**Timers**:
- `block-back-time-counter` — basic countdown with on_timer_end_action pattern
- `sale-timer` — sale % display with promo codes, timer
- `timer-sticky` — sticky top bar with timer + CTA button

**Payment** (full schemas with all nested options):
- `payment-accordion` — tabbed payment methods (Apple Pay / PayPal / Card) each with own nested config
- `express-checkout` — Stripe Express Checkout with button themes, layout, payment method toggles
- `stripe-form` — full Stripe Elements form with form-options (layout, wallets, terms), form-appearance (theme, variables)
- `checkout-summary` — order summary with original/discount/total text
- `one-click-pay-button` — 1-click upsell with price_id, success message, loading overlay
- `prices-list` — full price cards with 14-field override per price, comparison periods, features list

**Subscription management**:
- `update-subscription-button` — update sub with success action pattern
- `cancel-subscription-button` — cancel with period-end/immediate option

**Paywall/content**:
- `paywall-selector` — trial price toggle with paywall_slug redirects per option
- `before-after-animated` — before/after comparison with arrow, JS show-condition
- `personalization-block` — shows user's selected goals from quiz via `{variable}` syntax
- `background-draggable` — draggable before/after background

**Utility**:
- `lottie` — Lottie JSON animation with loop/autoplay options
- `answer-hint` — typing hint with `type-effect` class for typewriter animation
- `redirect-url` — page redirect with optional delay
- `download-app-banners` — adaptive app store badges with QR code
- `slider-results` — image+title+text slider

### Shared patterns documented

- **payment_failed_actions** — 42 Stripe decline error codes, action: open_popup or js_callback
- **on_timer_end_action** — none / open_popup / js_callback / redirect
- **on_end** (interactive blocks) — next-screen / undisable / nothing
- **css_variables** per block — override CSS custom properties at block level

### Editor configuration objects

Two global objects documented:
- `window.availableBlockProperties` — block metadata (title, category, icon, properties list, maxCount, hidden, cannotChangeType, css_type)
- `window.blocksPropertiesConfig` — property definitions (title, type, values enum, placeholder, conditional show_on_property)

---

## Data Sources

- Chrome DevTools MCP: `list_network_requests`, `get_network_request`, `evaluate_script`, `take_snapshot`
- Admin panel pages: `/cabinet?project_id=956` (analytics), `/cabinet/quizzes/create`, `/cabinet/quizzes/3555/edit`
- JS globals: `window.availableBlockProperties`, `window.blocksPropertiesConfig`, `window.addBlock()`, CodeMirror JSON editor
- Network: 8 analytics POST requests, subscription level check, timezone endpoint
