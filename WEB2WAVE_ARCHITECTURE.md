# Web2Wave Platform Architecture

A complete technical specification for rebuilding the web2wave quiz funnel and paywall system.

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [File Structure](#2-file-structure)
3. [Global State Objects](#3-global-state-objects)
4. [EJS Template System](#4-ejs-template-system)
5. [CSS Theming System](#5-css-theming-system)
6. [Content Block Types](#6-content-block-types)
7. [Quiz Engine](#7-quiz-engine)
8. [Paywall System](#8-paywall-system)
9. [Popup System](#9-popup-system)
10. [Payment Integration](#10-payment-integration)
11. [Branching & Conditional Logic](#11-branching--conditional-logic)
12. [Hooks & Lifecycle](#12-hooks--lifecycle)
13. [Downsell Implementation](#13-downsell-implementation)
14. [Analytics Integration](#14-analytics-integration)
15. [URL Routing & Navigation](#15-url-routing--navigation)
16. [Backend API & Admin Panel](#16-backend-api--admin-panel)
17. [Authentication & Session](#17-authentication--session)
18. [Project Configuration](#18-project-configuration)
19. [Plans & Prices Backend](#19-plans--prices-backend)
20. [Webhook System](#20-webhook-system)
21. [Admin Panel Navigation](#21-admin-panel-navigation)
22. [Paywall Editor & Screen Architecture](#22-paywall-editor--screen-architecture)
23. [Quiz Editor & Screen Architecture](#23-quiz-editor--screen-architecture)
24. [Subscription Management](#24-subscription-management)
25. [Analytics Dashboard](#25-analytics-dashboard)
26. [Quiz Creation Form](#26-quiz-creation-form)
27. [Complete Block JSON Schemas](#27-complete-block-json-schemas)

---

## 1. System Overview

Web2wave is a white-label quiz funnel platform with two main components:

```
┌─────────────────────────────────────────────────────────────────┐
│                        QUIZ FUNNEL                               │
│  /{quiz_slug}#screen_1 → #screen_2 → ... → #screen_N            │
│                                                                  │
│  JavaScript: app.bundle.js + app.js                             │
│  Data: window.quiz.screens[]                                     │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             │ submitForm() → /paywall/{slug}
                             │ OR onBeforeSubmit() custom redirect
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                        PAYWALL                                   │
│  /paywall/{paywall_slug}?quiz_id=X&user_id=Y                    │
│                                                                  │
│  JavaScript: app.bundle.js + payment-page.js                    │
│  Data: window.paywall, window.popups[], window.paywallContent   │
└─────────────────────────────────────────────────────────────────┘
```

### Deployment Model

Each client gets a custom subdomain pointing to the same platform:
- `glam.web2wave.com` (internal demo)
- `quiz.momslab.app`
- `go.photoshield.ai`
- `quiz.the.coach`

All use identical JavaScript bundles versioned with `?v=0.0.2874`.

---

## 2. File Structure

### JavaScript Files

| File | Lines | Purpose | Used On |
|------|-------|---------|---------|
| `app.bundle.js` | 8109 | Core framework (Popup class, TemplateManager, AnalyticsManager, w2w utils) | Quiz + Paywall |
| `app.js` | ~3700 | Quiz screen manager, navigation, form handling | Quiz only |
| `payment-page.js` | 4407 | Payment forms (Stripe, Paddle, PayPal, Solidgate), popup initialization | Paywall only |

### Asset Files

| File | Size | Purpose |
|------|------|---------|
| `style.min.css` | ~144KB | Main stylesheet (minified, single line) |
| `screen-content-template.ejs` | ~3185 lines | EJS template for rendering all content blocks |
| `theme-default.css` | 32 lines | Default theme CSS variables (orange/brown palette) |
| `theme-cool-blue.css` | 24 lines | Alternative theme CSS variables (blue palette) |

### Bundle Verification

All web2wave domains serve **identical** `payment-page.js`:
```
MD5: 95bbeba821db9b446edbef4e2fefcdcd
```

---

## 3. Global State Objects

### Quiz Page Globals

```javascript
window.quiz = {
  id: 12002,
  language: "en",
  custom_json: { screens_speed: 100 },
  screens: [...],           // Array of screen definitions
  onBeforeSubmit: "..."     // Optional: JS function string for custom redirect
}

window.quiz_id = "12002"
window.quiz_version = "9"
window.paywall_id = "4223"          // Target paywall after quiz completion
window.paywall_slug = "/pw_name"    // Paywall URL slug

window.user_properties = {
  gender_split: "Male",
  email: "user@example.com",
  // ... collected from quiz answers
}
```

### Paywall Page Globals

```javascript
window.paywall = {
  id: 4223,
  slug: "pw_lite_2_weekly_plans",
  payment_system: "stripe",         // stripe | paddle | solidgate | paypal | hubx
  after_pay_redirect: { type: 0, id: 4085 },
  language: "en",
  custom_css: "...",
  custom_head_html: "..."
}

window.paywall_id = "4223"
window.paywall_version = "5"

window.paywallContent = {
  content: [...],           // Array of content blocks (same structure as screens)
  screen_type: "",
  id: "paywall",
  style: ""
}

window.popups = [
  { id: "popup_2", content: [...], onclose: "", onclose_url: "" },
  { id: "popup_3", content: [...] }   // Optional: downsell popup
]

window.paywall_products = {
  currency: "USD",
  product_info: {
    product_data: {
      prices: [
        { id: "price_123", amount: 999, interval: "week", ... }
      ]
    }
  }
}
```

---

## 4. EJS Template System

### Template Architecture

Web2wave uses EJS (Embedded JavaScript) templates for server-side and client-side rendering:

```javascript
// Rendering a screen/popup
let html = TemplateManager.renderTemplate('screen-content', {
    screen: resolvedScreen,
    prices: window.paywall_products?.product_info.product_data.prices,
    product_info: window.paywall_products?.product_info,
    user_properties: window.user_properties
});
```

### Main Template: `screen-content-template.ejs`

The template iterates through `screen.content[]` array and renders each block based on `item.type`:

```ejs
<% screen.content.forEach(function(item, contentItemIndex) { %>

    <%# Skip hidden or conditionally invisible items %>
    <% if (item.hidden) { return } %>

    <% if (item['show-condition']) {
        let showCondition = evaluateFunction(item['show-condition'], user_properties);
        if (!showCondition) { return; }
    } %>

    <% if (item['visible'] == 'false' || item['visible'] == 'hide') { return; } %>

    <%# Render by type %>
    <% if (item.type=='title') { %>
        <h4 class="title <%- item.class %>" style="<%- item.style %>"
            data-block-area-index="<%-contentItemIndex%>">
            <%- __(item.content) %>
        </h4>
    <% } %>

    <% if (item.type=='options') { %>
        <%# Radio button group %>
    <% } %>

    <%# ... 60+ more block types ... %>

<% }) %>
```

### Common Template Attributes

Every content block supports:

| Attribute | Purpose |
|-----------|---------|
| `class` | Additional CSS class(es) |
| `style` | Inline CSS styles |
| `attributes` | Raw HTML attributes string |
| `hidden` | Boolean to hide block |
| `visible` | `'false'` or `'hide'` to hide |
| `show-condition` | JS function string for conditional display |
| `show_on_answer` | Show only when specific answer index is selected |
| `answers_alignment` | `'bottom'` to push answers to bottom of screen |

### Helper Functions in Templates

```javascript
// Text translation/interpolation (supports {property} placeholders)
__(item.content)

// Escape HTML for use in attribute values
escapeHtmlForAttribute(option.value)

// Replace leading emoji with styled span
replaceStartingEmojiWithSpan(text)

// Get URL query parameter
getParams('edit_mode')

// Platform detection
detectPlatform()  // Returns 'iOS', 'iPad', 'Android', or 'desktop'

// Price formatting utilities
getPriceInfo(price, comparisonPeriod)
```

### Recursive Template Rendering

Templates can recursively render nested content blocks:

```ejs
<% if (item.type == 'border-block') { %>
    <section class="main__community <%- item.class %>">
        <%- TemplateManager.renderTemplate('screen-content', {
            screen: item,                    // item becomes the new screen
            prices: window?.paywall_products?.product_info?.product_data?.prices,
            product_info: window?.paywall_products?.product_info
        }) %>
    </section>
<% } %>
```

---

## 5. CSS Theming System

### CSS Custom Properties Architecture

Web2wave uses CSS custom properties (variables) for theming. All color and style values reference these variables:

```css
/* Theme definition (in theme-*.css) */
:root {
  --primary-color: #ed7e1c;
  --primary-background: #f7f4f2;
  --secondary-background: #e5ead7;
  --light-background: #fff;
  --header-background: #d6c2b8;

  --button-background: #4f3422;
  --button-secondary-background: #4f3422;
  --button-disabled-background: #C0A091;
  --button-border: #120a04;
  --button-disabled-border: #4f3422;

  --active-element: #9bb168;

  --text-primary: #4f3422;
  --text-secondary: #736b66;
  --text-dark: #3f3c36;
  --text-light: #fff;

  --border-color: #d6c2b8;
  --border-color-faded: #c0a091;

  --shadow-color: #4b34250d;
  --shadow-color-strong: #00000040;

  --highlight-bg: #1e1e1e;
  --progress: #fff;
  --progress-track: #7d944d;
}
```

### Available Themes

| Theme | Primary Color | Button Background | Palette |
|-------|--------------|-------------------|---------|
| Default | `#ed7e1c` (orange) | `#4f3422` (brown) | Warm earth tones |
| Cool Blue | `#2c77b7` (blue) | `#1b4f72` (navy) | Cool professional |

### Theme-Specific CSS Rules

Themes can include component-specific overrides:

```css
/* In theme-default.css */
.pay-finish .btn-green {
    color: var(--primary-color);
    border: 1px solid var(--primary-color);
}

.pay-finish .btn-green path {
    fill: var(--primary-color);
}
```

### Design Token Categories in style.min.css

The main stylesheet also defines semantic design tokens:

```css
:root {
  /* Grayscale */
  --optimistic-gray-100: #161513;
  --optimistic-gray-90: #292723;
  /* ... through gray-10 */

  /* Brown tones */
  --mindful-brown-100: #251404;
  --mindful-brown-80: #4f3422;
  /* ... through brown-white */

  /* Green tones */
  --serenity-green-100: #191e10;
  --serenity-green-60: #7d944d;
  /* ... */

  /* Orange tones */
  --empathy-orange-100: #211300;
  --empathy-orange-40: #ed7e1c;
  /* ... */

  /* Yellow tones */
  --zen-yellow-50: #ffbd1a;
  /* ... */

  /* Purple tones */
  --gentle-purple-50: #8978e3;
  /* ... */
}
```

### Variable Usage in Components

```css
body {
    background-color: var(--primary-background);
    color: var(--text-primary);
    font-family: "Urbanist", sans-serif;
}

.button-green {
    background: var(--button-background);
    border: 1px solid var(--button-border);
    color: var(--text-light);
}

.button-green:disabled {
    background: var(--button-disabled-background);
    border-color: var(--button-disabled-border);
}

.main__panel {
    background-color: var(--light-background);
}

.card-plan__input:checked + .card-plan__inner {
    border-color: var(--primary-color);
}
```

---

## 6. Content Block Types

### Complete Block Type Catalog

Web2wave supports **92 content block types**, organized by category. Each block has a JSON `type` key and a set of configurable properties defined in `window.availableBlockProperties`.

> **Editor UI categories**: The block picker in the quiz/paywall editor groups blocks into 4 columns: **CONTENT**, **QUESTIONS**, **STRUCTURES**, **LOADERS**. The JSON `type` values below map to these UI labels.

#### Text & Layout

| Type | Description | Key Properties |
|------|-------------|----------------|
| `title` | Main heading (`<h4>`) | `content`, `style` |
| `sub-title` | Secondary heading (`<h3>`) | `content` |
| `sub-title-gray` | Muted subtitle | `content` |
| `paragraph` | Body text (`<p>`) | `content` |
| `html` | Raw HTML injection | `content`, `attributes` |
| `list` | Bullet list | `content[]`, `duration` (animation) |
| `image` | Image display | `src`, `alt`, `image_prompt` |
| `video` | Video embed | `src` |
| `lottie` | Lottie animation (UI: "Lottie Animation") | `src`, `options` |
| `background-draggable` | Draggable background element | `content` |
| `graph` | Graph visualization (1-2 lines + wavy) | `lines_count`, `graph_direction`, `line_1_colors[]`, `axis_x[]`, `axis_y[]` |
| `graph-new` | Graph v2 (UI: "Graph 2 - Beta") | `set_lines`, `top_down_1_colors[]`, `axis_x[]`, `axis_y[]` |
| `answer-hint` | Typing animation hint (UI: "Typing hint") | `content`, `class` |

#### Quiz Input Types

| Type | Description | Key Properties |
|------|-------------|----------------|
| `options` | Single-select radio buttons | `options[]`, `columns`, `name` |
| `options-multiple` | Multi-select checkboxes | `options[]`, `required_answer` |
| `options-images-small` | Image option cards | `options[].image`, `options[].content` |
| `options-image-horizontal` | Horizontal image cards | `options[]` |
| `options-multiple-images` | Multi-select with images | `options[]` |
| `options-evaluation` | Rating scale (1-10) | `options[]`, `text_left`, `text_right` |
| `options-vertical` | Vertical text options | `options[]` |
| `email` | Email input field | `name`, `placeholder` |
| `text` | Text input field | `name`, `placeholder`, `required` |
| `password` | Password input | `name` |
| `number` | Number input | `name`, `min`, `max` |
| `date` | Date picker | `name` |
| `date-format` | Formatted date picker | `format` |
| `time` | Time picker | `name`, `content` (default) |
| `time-input` | Time text input | `name` |
| `time-select` | Time dropdown | `name` |
| `time-format` | Formatted time picker | `format` |
| `duration` | Duration dropdown | `options[]` |
| `country` | Country autocomplete | `name`, `placeholder` |
| `city` | City input | `name` |
| `range-slider` | Image + slider | `options[]`, `start_option`, `title` |
| `text-range-slider` | Text + slider | `options[]`, `start_option` |
| `range-4-variants` | 4-option range selector | `variant1-4`, `textLeft`, `textRight` |
| `file-upload` | File upload input | `url`, `accept_types`, `callback` |
| `required-checkbox` | Checkbox input (UI: "Checkbox") | `name`, `content`, `required`, `default` |
| `options-evaluation` | Rating scale 1-5 (UI: "Rate 1-5") | `options[]`, `text_left`, `text_right` |
| `weight` | Weight input with kg/lbs tabs | `second`, `min_kg`, `max_kg`, `min_lbs`, `max_lbs`, `tab_text_style` |
| `height` | Height input with cm/ft tabs | `second`, `min_cm`, `max_cm`, `min_ft`, `max_ft`, `tab_text_style` |
| `liking` | Tinder-style swipe cards (UI: "Tinder Like") | `options[]`, `text_left`, `text_right`, `image_left`, `image_right` |
| `city` | Geolocation autocomplete (UI: "Geo Location Select") | `label`, `placeholder`, `name`, `required` |
| `translations` | Language selector (UI: "Translations switcher") | `language_list_type` |

#### Interactive Elements

| Type | Description | Key Properties |
|------|-------------|----------------|
| `scratch-discount` | Scratch-off discount reveal (UI: "Interactive: Scratch Discount") | `scratch_image`, `scratch_color`, `reveal_text`, `on_end`, `css_variables` |
| `signature` | Signature canvas (UI: "Interactive: Signature") | `name`, `required` |
| `spin-wheel` | Prize spin wheel (UI: "Interactive: Spin the Wheel") | `segment_1`-`segment_6`, `selected_segment`, `button_text`, `on_end`, `hide_button_on_spin` |

#### Buttons & Actions

| Type | Description | Key Properties |
|------|-------------|----------------|
| `button` | Quiz navigation button (UI: "Button Next") | `content`, `onclick` |
| `button-link` | External link button (UI: "Button with Link") | `url`, `content` |
| `button-after-pay` | Post-purchase button (UI: "Button to After pay") | `content`, `url` |
| `button-inline` | Inline/normal button (UI: "Button - Normal") | `content`, `attrs` |
| `pay-button` | Payment trigger button (UI: "Button to Pay") | `content`, `pay_button_onclick`, `css_variables` |
| `one-click-pay-button` | 1-click upsell purchase (UI: "Button Upsell 1 click") | `price_id`, `paypal_price_id`, `label`, `success_message`, `success_message_type`, `success_message_seconds`, `show_loading_overlay`, `upsell_failed_action` |
| `update-subscription-button` | Update subscription button | `price_id`, `subscription_id`, `label`, `success_action`, `success_message` |
| `cancel-subscription-button` | Cancel subscription button | `content`, `subscription_id`, `cancel_at_period_end`, `cancel_success_action` |

#### Payment Forms

| Type | Description | Key Properties |
|------|-------------|----------------|
| `stripe-form` | Stripe Elements form | `form-options`, `form-appearance`, `add_email_field` |
| `stripe-embedded-form` | Stripe embedded checkout | - |
| `stripe-payment-request-button` | Apple/Google Pay | `options`, `request_shipping` |
| `express-checkout` | Express checkout buttons | `options`, `apple_pay_product_info` |
| `paddle-form` | Paddle checkout | `paddle-form-settings` |
| `paypal-button` | PayPal button | `options`, `onlyPaypal` |
| `paypal-card-form` | PayPal card fields | `Submit Button Text` |
| `primer-form` | Primer checkout | `form-options` |
| `hubx-form` | Hubx checkout | `form-options` |
| `solidgate-form` | Solidgate checkout | `form-options` |
| `payment-accordion` | Payment method tabs | `options[].type` (card/paypal/applepay) |

#### Paywall Components

| Type | Description | Key Properties |
|------|-------------|----------------|
| `prices-list` | Subscription plan cards | `prices_override[]`, `pay_button_onclick`, `button_text`, `selected_price`, `comparison-period`, `period-interval`, `list_position`, `price_content[]`, `more_button_text` |
| `checkout-summary` | Order summary | `content`, `original_price_text`, `discount_text`, `total_text` |
| `safe-checkout-banners` | Trust badges (Visa, MC, etc.) | - |
| `powered-stripe` | "Powered by Stripe" badge | - |
| `tos-check` | Terms checkbox | `content` |
| `payment-terms` | Payment terms text | `content` |
| `block-back-time-counter` | Timer countdown (UI: "Timer") | `content`, `time`, `on_timer_end_action`, `on_timer_end_popup_id` |
| `timer-sticky` | Sticky countdown + CTA | `content`, `time`, `pay_button_onclick`, `Button text`, `on_timer_end_action` |
| `sale-timer` | Sale timer with promocode (UI: "Timer with Promocode") | `time`, `sale`, `sale_old`, `user`, `user_old`, `on_timer_end_action` |
| `paywall-selector` | Trial price toggle (UI: "Trial price selector") | `content`, `selected_index`, `options[].content`, `options[].paywall_slug` |
| `before-after-animated` | Before/after comparison with arrow | `content.before_text/after_text/before_image/after_image/arrow_image`, `show-condition` |
| `personalization-block` | Selected goals display | `blocks[].icon/text/option` |
| `payment-accordion` | Payment method tabs | `options[].type` (stripe-payment-request-button/paypal/card), each with nested config |
| `subscriptions-list` | User's active subscriptions (UI: "User Subscription List") | - |
| `toggle` | Toggle switch element | `label`, `name`, `default`, `js_callback` |
| `container` | Nested block container | `columns` (1-4), `horizontal_spacing`, `vertical_spacing`, `width`, `content[]` |

#### Progress & Loading

| Type | Description | Key Properties |
|------|-------------|----------------|
| `spinner` | Loading spinner | - |
| `progress-circle` | Circular progress | `time`, `percent`, `on_progress_end` |
| `progress-bars` | Multiple progress bars | `options[]`, `duration`, `progress_complete_content` |
| `progress-bar-cards` | Progress cards slider (UI: "Progress bars cards") | `options[]`, `Delay in Miliseconds` |
| `slider-image-text` | Image+text slider (UI: "Slider: Image+Text") | `options[]` |

#### Reviews & Social Proof

| Type | Description | Key Properties |
|------|-------------|----------------|
| `review` | Star rating review | `title`, `content`, `name`, `star_rating` |
| `review-fb` | Facebook-style review | `name`, `image`, `date`, `comment` |
| `review-card` | Expert/testimonial card | `name`, `image`, `content` |
| `auto-swiper` | Auto-scrolling slider | `options[]`, `Delay in Miliseconds` |
| `auto-swiper-reviews` | Reviews carousel | `options[]` |
| `slider-results` | Before/after slider | `content[]`, `hide_header` |
| `customers-joined` | Customer count ticker (UI: "Customers joined") | `title`, `customers[]` |
| `twitter-review` | Twitter-style review (UI: "Review: Twitter") | `username`, `content`, `likes` |

#### Containers & Layout

| Type | Description | Key Properties |
|------|-------------|----------------|
| `border-block` | Bordered section wrapper | `content[]` |
| `columns` | Multi-column layout | `content[]` |
| `faq-question` | Expandable FAQ item | `title`, `content` |
| `preview-steps` | Multi-step preview slider | `steps[]` |

#### Utility & Special

| Type | Description | Key Properties |
|------|-------------|----------------|
| `js-script` | Execute custom JavaScript | `content`, `timeout` |
| `popup-email` | Email capture popup | Similar to `email` |
| `download-app-banners` | App store badges (UI: "Download App Banners") | `app_store_link`, `google_play_link` |
| `download-app-email-btn` | Email download link (UI: "Download App Email Btn") | `content` |
| `send-download-link` | Email download link button | `content` |
| `redirect-url` | Page redirect | `url`, `delay` |
| `answer-hint` | Contextual hint | `content` |
| `block-back-time-counter` | Block back navigation timer | `time` |
| `sort-select` | Sortable select dropdown | - |
| `graph-linear` | Linear graph display | `options[]`, `axis_y_color` |

### Editor UI Name → JSON Type Mapping

**CONTENT column:**
| UI Name | JSON `type` |
|---------|-------------|
| HTML | `html` |
| Background Draggable | `background-draggable` |
| Button Next | `button` |
| Button with Link | `button-link` |
| Graph | `graph` |
| Graph 2 - Beta | `graph-new` |
| Image | `image` |
| JS Code | `js-script` |
| List | `list` |
| Paragraph | `paragraph` |
| Sub title gray | `sub-title-gray` |
| Sub-title | `sub-title` |
| Title | `title` |
| Typing hint | `answer-hint` |
| Video | `video` |

**QUESTIONS column:**
| UI Name | JSON `type` |
|---------|-------------|
| Checkbox | `required-checkbox` |
| Country | `country` |
| Date 3 Dropdowns | `date-format` |
| Date field | `date` |
| Email field | `email` |
| Email popup | `popup-email` |
| File Upload | `file-upload` |
| Geo Location Select | `city` |
| Height | `height` |
| Interactive: Scratch Discount | `scratch-discount` |
| Interactive: Signature | `signature` |
| Interactive: Spin the Wheel | `spin-wheel` |
| Multiple choice | `options-multiple` |
| Multiple choice Images | `options-multiple-images` |
| Number field | `number` |
| Password field | `password` |
| Range 4 variants | `range-4-variants` |
| Range slider | `range-slider` |
| Rate 1-5 | `options-evaluation` |
| Select with sorting | `sort-select` |
| Single choice | `options` |
| Single choice Images small | `options-images-small` |
| Single choice Images+Label | `options-images` |
| Text field | `text` |
| Text range slider | `text-range-slider` |
| Time 3 Dropdowns | `time-format` |
| Time field | `time` |
| Tinder Like | `liking` |
| Translations switcher | `translations` |
| Weight | `weight` |
| Single choice Images Horizontal | `options-image-horizontal` |

**STRUCTURES column:**
| UI Name | JSON `type` |
|---------|-------------|
| Button Update Subscription | `update-subscription-button` |
| Container | `container` |
| Customers joined | `customers-joined` |
| Download App Banners | `download-app-banners` |
| Download App Email Btn | `send-download-link` |
| FAQ question | `faq-question` |
| Lottie Animation | `lottie` |
| Redirect to URL | `redirect-url` |
| Review: Card with stars | `review` |
| Review: Expert card | `review-card` |
| Review: Facebook | `review-fb` |
| Review: Twitter | `twitter-review` |
| Slider: Image+Title+Text | `slider-results` |
| Toggle | `toggle` |
| Trial price selector | `paywall-selector` |
| User Subscription Cancel Button | `cancel-subscription-button` |
| User Subscription List | `subscriptions-list` |

**LOADERS column:**
| UI Name | JSON `type` |
|---------|-------------|
| Progress bars | `progress-bars` |
| Progress bars cards | `progress-bar-cards` |
| Progress Circle | `progress-circle` |
| Slider: Image+Text | `auto-swiper` |
| Slider: User reviews | `auto-swiper-reviews` |
| Spinner | `spinner` |

**PAYWALL column** (blocks primarily used on payment screens):
| UI Name | JSON `type` |
|---------|-------------|
| Before&After with Arrow | `before-after-animated` |
| Button - Normal | `button-inline` |
| Button to After pay | `button-after-pay` |
| Button to Pay | `pay-button` |
| Button Upsell 1 click | `one-click-pay-button` |
| Checkout summary | `checkout-summary` |
| Hubx Form | `hubx-form` |
| Paddle Form | `paddle-form` |
| Payment Method Selector | `payment-accordion` |
| Payment Terms | `payment-terms` |
| Payments system banners | `safe-checkout-banners` |
| PayPal button | `paypal-button` |
| Powered by Stripe | `powered-stripe` |
| Prices list | `prices-list` |
| Primer Form | `primer-form` |
| Selected Goals | `personalization-block` |
| Solidgate Checkout Form | `solidgate-form` |
| Stripe Address Element | `stripe-address-element` |
| Stripe Checkout Form | `stripe-form` |
| Stripe Embedded Form | `stripe-embedded-form` |
| Stripe Payment Request | `stripe-payment-request-button` |
| Stripe Wallets Express | `express-checkout` |
| Terms checkbox | `tos-check` |
| Timer | `block-back-time-counter` |
| Timer sticked to top | `timer-sticky` |
| Timer with Promocode | `sale-timer` |

### Block Type Examples

#### Options (Single Select)
```javascript
{
  type: "options",
  name: "goal",
  class: "goal-options",
  columns: 2,
  options: [
    { content: "Lose weight", value: "lose_weight", image: "/icons/weight.svg" },
    { content: "Build muscle", value: "build_muscle", image: "/icons/muscle.svg" },
    { content: "Get healthier", value: "get_healthy", onclick: "health_screen" }
  ]
}
```

#### Prices List
```javascript
{
  type: "prices-list",
  pay_button_onclick: "popup_2",
  selected_price: 1,
  list_position: "horizontal",
  "comparison-period": "day",
  more_button_text: "See what's included",
  button_text: "Start Now",
  prices_override: [
    {
      title: "1-Week Trial",
      price_old: "$9.99",
      price_with_period: "$4.99/week",
      price_comparison_amount: "0.71",
      price_comparison_period: "/day",
      special_offer: "BEST VALUE",
      bottom_label: "then $9.99/week"
    }
  ]
}
```

#### Progress Circle with Questions
```javascript
{
  type: "progress-circle",
  time: "5000",
  percent: 100,
  on_progress_end: "nextScreen",
  questions_popups: [
    {
      title: "What's your fitness level?",
      image: "/img/fitness.png",
      options: ["Beginner", "Intermediate", "Advanced"]
    }
  ]
}
```

---

## 7. Quiz Engine

### Quiz Top-Level Structure (window.quiz)

```javascript
window.quiz = {
  screens: [...],              // Array of screen objects (see below)
  onBeforeSubmit: "",          // JS code or "" — runs before submitting quiz to paywall
  custom_json: null,           // Optional custom JSON data attached to quiz
  is_after_pay: 0,             // 0 = normal quiz, 1 = post-payment quiz
  language: "en"               // Quiz language code
};
```

- `onBeforeSubmit`: If non-empty, this JS code executes before navigating to the paywall. Can be used for custom redirects, validation, or data transformation.
- `is_after_pay`: When set to `1`, this quiz is shown AFTER payment (post-purchase onboarding flow).
- `custom_json`: Arbitrary JSON data that can be read by custom JS code within blocks.

### Screen Data Structure

```javascript
// window.quiz.screens[i]
{
  id: "screen_1",                    // URL hash identifier
  id_for_analytics: "welcome",       // Analytics event name
  class: "custom-class",             // Additional CSS class
  style: "background: #fff;",        // Inline styles (supports JS evaluation)
  background_color: "#ffffff",
  background_image: "https://...",

  content: [                         // Array of content blocks
    {
      type: "title",
      content: "Welcome!",
      style: "color: red;"
    },
    {
      type: "answers",
      answers: [
        { label: "Option A", value: "a", user_property: "choice" },
        { label: "Option B", value: "b", user_property: "choice" }
      ]
    },
    {
      type: "button",
      content: "Continue",
      onclick: "nextScreen"          // Or custom JS
    }
  ]
}
```

### Screen Navigation (app.js)

```javascript
// ScreensManager class
this.moveToNextScreen = function() {
    if (self.stepIndex < self.quizData.screens.length - 1) {
        // Check for skip conditions
        if (isSkipScreen(self.quizData.screens[self.stepIndex + 1])) {
            // Find next non-skipped screen
            for (let i = self.stepIndex + 2; i < self.quizData.screens.length; i++) {
                if (!isSkipScreen(self.quizData.screens[i])) {
                    self.stepIndex = i;
                    break;
                }
            }
        } else {
            self.stepIndex++;
        }
        self.updateSteps();
    } else {
        self.submitForm();  // Last screen → go to paywall
    }
};

this.moveToSection = function(sectionName) {
    for (let index = 0; index < this.quizData.screens.length; index++) {
        if (sectionName == this.quizData.screens[index].id) {
            self.stepIndex = index;
            self.updateSteps();
            return true;
        }
    }
    return false;
};
```

### Screen Rendering (app.js)

```javascript
this.renderScreen = function(callback) {
    let screen = this.quizData.screens[this.stepIndex];

    // Resolve conditional properties
    let resolvedScreen = w2w.resolveConditionalProperties(screen, window.user_properties);

    // Resolve each content block
    resolvedScreen.content = resolvedScreen.content.map(block =>
        w2w.resolveConditionalProperties(block, window.user_properties)
    );

    // Render via EJS template
    let html = TemplateManager.renderTemplate('screen-content', {
        screen: resolvedScreen,
        prices: window.paywall_products?.product_info.product_data.prices,
        currency: window.paywall_products?.currency
    });

    $("[data-screens-list]").html(html).fadeIn({ duration: getAnimationDuration() });
};
```

---

## 8. Paywall System

### Paywall URL Format

```
/paywall/{slug}?quiz_id=X&quiz_version=Y&user_id=Z
```

Query params are passed from quiz `submitForm()`:
- `quiz_id` - Source quiz identifier
- `quiz_version` - Quiz version for A/B testing
- `user_id` - Analytics user ID (UUID)
- UTM params - Forwarded for attribution

### Paywall Content Structure

Same as quiz screens - uses `TemplateManager.renderTemplate('screen-content', ...)` with `window.paywallContent`.

### Price List Rendering

```javascript
// window.paywallContent.content[].type === 'prices-list'
{
  type: "prices-list",
  period_interval: "day",
  button_text: "Get My Plan",
  pay_button_onclick: "popup_2",     // Opens checkout popup
  selected_price: "1",               // Default selected index
  prices_override: [                 // Display overrides
    {
      title: "1-Week Plan",
      price_old: "<s>$14.99</s>",
      price_with_period: "$9.99",
      price_comparison_amount: "1.43",
      price_comparison_period: "/day"
    }
  ]
}
```

---

## 9. Popup System

### Popup Class (app.bundle.js, lines 4605-4966)

```javascript
class Popup {
  constructor(options) {
    this.options = {
      attributeOpenButton: "data-popup",      // [data-popup="popup_2"]
      attributeCloseButton: "data-close",     // [data-close]
      classes: {
        popup: "popup",
        popupContent: "popup__content",
        popupActive: "popup_show",
        bodyActive: "popup-show"
      },
      hashSettings: {
        location: true,      // Update URL hash
        goHash: true         // Open popup on page load if hash present
      },
      on: {
        beforeOpen: function() {},
        afterOpen: function() {},
        beforeClose: function() {},
        afterClose: function() {}    // ← DOWNSELL TRIGGER POINT
      }
    };
  }

  open(selectorValue) {
    // Add popup_show class, update hash, fire callbacks
  }

  close(selectorValue) {
    this.options.on.beforeClose(this);
    // Remove popup_show class, fire events
    this.options.on.afterClose(this);
    document.dispatchEvent(new CustomEvent("afterPopupClose", { detail: { popup: this } }));
  }
}
```

### Popup HTML Template (payment-page.js, line 4283)

```html
<div id="${popup.id}"
     data-popup-id="${popup.id}"
     aria-hidden="true"
     class="popup${popupClass}"
     style="${popupStyle}"
     data-onclose="${popup.onclose || ''}"
     data-onclose-url="${popup.onclose_url}">
    <div class="popup__wrapper">
        <div class="popup__content plan-popup" style="${backgroundStyle}">
            <button data-close type="button" class="plan-popup__close">
                <svg><!-- X icon --></svg>
            </button>
            <div class="popup__body">
                <div data-popup-content>
                    ${TemplateManager.renderTemplate('screen-content', {screen: popup})}
                </div>
            </div>
        </div>
    </div>
</div>
```

### Popup Navigation

- **Open**: Click `[data-popup="popup_2"]` or navigate to `#popup_2`
- **Close**: Click `[data-close]` button, click outside content, or press Escape
- **Hash sync**: URL updates to `#popup_2` when opened

---

## 10. Payment Integration

### Supported Payment Providers

| Provider | Class | Form Selector |
|----------|-------|---------------|
| Stripe Elements | `StripeElementsIntentForm` | `#checkout-form` |
| Stripe Embedded | `StripePaymentForm` | `#stripe-embedded-form` |
| Paddle | `PaymentPaddleForm` | `.paddle-form` |
| PayPal | `PayPalPaymentForm` | PayPal SDK |
| Solidgate | `SolidgatePaymentForm` | `#solidgate-form` |
| CloudPayments | `CloudPaymentForm` | Modal |
| Primer | `PrimerPaymentForm` | Primer SDK |
| Hubx | `HubxPaymentForm` | Hubx SDK |
| Unlimit | `UnlimitPaymentForm` | Unlimit SDK |

### Payment Flow (payment-page.js)

```javascript
// 1. Initialize payment form based on paywall.payment_system
if (paymentMethod == 'stripe') {
    paymentForm = new StripeElementsIntentForm(
        paymentFormEl,
        publicKey,
        testPublicKey,
        [isCorrectTestSecretKeys, isCorrectSecretKeys],
        options,
        appearance
    );
}

// 2. On form submit
async submit() {
    // Check for double subscription
    const checkDoublePayment = await paymentService.checkDoubleSubscription(priceId);

    // Create payment intent
    const response = await $.ajax({
        url: getPaymentUrl('/stripe/create-subscription'),
        method: 'POST',
        data: requestBody
    });

    // Confirm with Stripe
    const { error } = await stripe.confirmPayment({
        elements: this.elements,
        confirmParams: { return_url: getPaymentUrl('/stripe/pay-finish') }
    });
}

// 3. Success redirect
window.location.href = getPaymentUrl('/stripe/pay-finish', { auto_redirect: 1 });
```

### PaymentService Class

```javascript
class PaymentService {
    async checkDoubleSubscription(priceId) {
        // API call to check if user already subscribed
        // Returns { error: string, redirect: url } or { success: true }
    }
}
```

---

## 11. Branching & Conditional Logic

### Skip Screen Conditions

Screens can be conditionally skipped based on `user_properties`:

```javascript
// Screen definition
{
  id: "male_only_screen",
  skip_conditions: {
    type: "AND",  // or "OR"
    rules: [
      { property: "gender_split", operator: "not_equals", value: "Male" }
    ]
  }
}

// Evaluation (app.bundle.js)
w2w.evaluateConditions = function(conditions, user_properties) {
    const evaluator = (rule) => {
        const userValue = user_properties[rule.property];
        switch (rule.operator) {
            case "equals": return userValue == rule.value;
            case "not_equals": return userValue != rule.value;
            case "contains": return String(userValue).includes(rule.value);
            case "exists": return userValue !== undefined && userValue !== "";
            // ... more operators
        }
    };

    if (conditions.type === "AND") {
        return conditions.rules.every(evaluator);
    } else {
        return conditions.rules.some(evaluator);
    }
};
```

### Conditional Properties

Any property can have conditional variants:

```javascript
{
  type: "title",
  content: "Default Title",
  conditional_content: [
    {
      conditions: { type: "AND", rules: [{ property: "gender", operator: "equals", value: "female" }] },
      value: "Title for Women"
    }
  ]
}

// Resolution
w2w.resolveConditionalProperties = function(object, user_properties) {
    // For each property with conditional_* variant,
    // evaluate conditions and use matching value
};
```

### Button Actions

```javascript
// data-screen-next attribute values
"nextScreen"           // Default: go to next screen
"#screen_id"           // Jump to specific screen
"popup_2"              // Open popup
"https://..."          // External redirect
"submitForm"           // Submit quiz and go to paywall
```

---

## 12. Hooks & Lifecycle

### Quiz Hooks

#### onBeforeSubmit

Executed before redirecting to paywall. Can perform custom redirect logic:

```javascript
// Set in window.quiz.onBeforeSubmit (string that gets eval'd)
window.quiz.onBeforeSubmit = `
function redirectWithParams() {
    const currentParams = window.location.search;
    let basePath = '';

    if (window.user_properties.gender_split === 'Male') {
        basePath = 'https://quiz.the.coach/m_sias_new';
    } else {
        basePath = 'https://quiz.the.coach/f_first_mw';
    }

    window.location.href = basePath + currentParams;
}
redirectWithParams();
`;

// Execution (app.js line 1008)
if (isFunctionString(self.quizData.onBeforeSubmit)) {
    evaluateFunction(self.quizData.onBeforeSubmit, window.user_properties, function() {
        location.href = createUrlWithParams(baseUrl, params);
    });
} else {
    location.href = createUrlWithParams(baseUrl, params);
}
```

### Paywall Hooks

#### Popup afterClose (CRITICAL for downsell)

```javascript
// payment-page.js lines 4363-4385
afterClose: function(popup) {
    let onclose = $(popup.targetOpen.element).attr('data-onclose');
    let onclose_url = $(popup.targetOpen.element).attr('data-onclose-url');

    if (onclose == 'redirect') {
        window.location.href = __(onclose_url);
    } else if (onclose) {
        // Opens another popup after 500ms delay
        setTimeout(function() {
            PopupInstance.open('#' + onclose);
        }, 500);
    }
}
```

---

## 13. Downsell Implementation

### Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     PAYWALL PAGE                                 │
│  window.popups = [                                              │
│    {                                                            │
│      id: "popup_2",              ← Checkout popup               │
│      onclose: "popup_3",         ← Trigger downsell on close    │
│      onclose_url: "popup_3",                                    │
│      content: [stripe-form, ...]                                │
│    },                                                           │
│    {                                                            │
│      id: "popup_3",              ← Downsell popup               │
│      content: [                                                 │
│        { type: "title", content: "60% OFF!" },                  │
│        { type: "button-link", url: "/paywall/downsell_slug" }   │
│      ]                                                          │
│    }                                                            │
│  ]                                                              │
└─────────────────────────────────────────────────────────────────┘
```

### HTML Rendering

```html
<!-- popup_2 with downsell trigger -->
<div id="popup_2"
     class="popup"
     data-onclose="popup_3"           <!-- popup ID to open -->
     data-onclose-url="popup_3">      <!-- same value -->
```

### Trigger Mechanism (payment-page.js)

```javascript
// Lines 4254-4255: Set attributes from window.popups data
$popupEl.attr('data-onclose', popup.onclose || '');
$popupEl.attr('data-onclose-url', popup.onclose_url || '');

// Lines 4363-4376: afterClose handler reads attributes
afterClose: function(popup) {
    let onclose = $(popup.targetOpen.element).attr('data-onclose');
    let onclose_url = $(popup.targetOpen.element).attr('data-onclose-url');

    if (onclose == 'redirect') {
        window.location.href = __(onclose_url);
    } else if (onclose) {
        setTimeout(function() {
            PopupInstance.open('#' + onclose);  // Opens popup_3
        }, 500);
    }
}
```

### Downsell Flow

1. User opens checkout (`#popup_2`)
2. User closes without paying (clicks X or outside)
3. `afterClose` callback fires
4. Reads `data-onclose="popup_3"` from DOM
5. After 500ms, calls `PopupInstance.open('#popup_3')`
6. Downsell popup shows with discount offer
7. CTA button links to separate downsell paywall with lower prices

### Admin Panel Configuration (Reverse-Engineered)

The `onclose` property is configured in the **Paywall Editor** → select a **Popup screen** → **SCREEN PROPERTIES** section:

```
┌─────────────────────────────────────────────────────────────────┐
│  SCREEN PROPERTIES                                               │
│                                                                  │
│  ID: [popup_2]                                                   │
│  Type: [Popup screen ▼]                                          │
│                                                                  │
│  ON CLOSE:  [dropdown ▼]                                         │
│    ┌────────────────────────────┐                                │
│    │ On close: Do nothing       │  ← onclose: ""                 │
│    │ On close: Redirect to URL  │  ← onclose: "redirect"        │
│    │ Open popup #popup_3        │  ← onclose: "popup_3"         │
│    └────────────────────────────┘                                │
│                                                                  │
│  The dropdown dynamically lists all popup screens                │
│  in the current paywall as "Open popup #<id>" options            │
└─────────────────────────────────────────────────────────────────┘
```

**ON CLOSE dropdown values map to JSON:**

| UI Option | `onclose` value | Behavior |
|-----------|----------------|----------|
| `On close: Do nothing` | `""` (empty string) | Popup closes, nothing happens |
| `On close: Redirect to URL` | `"redirect"` | Redirects to `onclose_url` value |
| `Open popup #popup_3` | `"popup_3"` | Opens the specified popup after 500ms delay |

**Key observations:**
- Only **Popup screen** type screens have the "ON CLOSE" setting (Normal screens don't)
- The dropdown auto-populates with all other popup screens in the paywall
- `onclose: ""` (empty string) = Do nothing, `onclose` key absent = no setting configured
- The "ON PAY BUTTON CLICK" dropdown on blocks (e.g., Timer, Prices list) controls which popup opens on purchase action:
  - `"Open Standard Checkout form"` — native Stripe checkout
  - `"Open Popup #popup_2"` — opens specified popup
  - `"Scroll to #payment-form"` — scrolls to embedded form
  - `"Redirect to price URL"` — external redirect
  - `"But with 1 click selected price"` — instant 1-click purchase

### Downsell Paywall Pattern (Real Example: pw_downsell_lite_2)

```
┌─────────────────────────────────────────────────────────────────┐
│  Paywall: pw_downsell_lite_2 (3 screens)                        │
│                                                                  │
│  Screen 1: "paywall" (Normal screen)                             │
│    ├─ Timer sticky (300s) → ON PAY BUTTON: Open Popup #popup_2  │
│    ├─ Prices list (week/month/year) → pay_button_onclick: popup_2│
│    ├─ Stripe Payment Request button                              │
│    └─ Reviews, testimonials, etc.                                │
│                                                                  │
│  Screen 2: "popup_2" (Popup screen) — Stripe Checkout            │
│    ├─ Title: "Select your payment method"                        │
│    ├─ Checkout summary (shows price, discount)                   │
│    ├─ Stripe Checkout Form (elements-intent mode)                │
│    ├─ Safe checkout banners                                      │
│    └─ ON CLOSE: "Do nothing" (could be "Open popup #popup_3")   │
│                                                                  │
│  Screen 3: "popup_3" (Popup screen) — Downsell Offer             │
│    ├─ Image: "Special Offer" animated graphic                    │
│    ├─ Title: "Last Chance to Get AirSwap PRO at 60% OFF!"        │
│    ├─ Feature list with urgency messaging                        │
│    └─ Button-link → redirects to separate downsell paywall URL   │
│         (e.g., /paywall/downsell_form-lite)                      │
│                                                                  │
│  Flow: paywall → [Buy] → popup_2 → [Close] → popup_3 → redirect │
└─────────────────────────────────────────────────────────────────┘
```

### Block-Level pay_button_onclick Property

Multiple block types support `pay_button_onclick` in their JSON, which determines what happens when the user clicks "Buy":

```javascript
// In paywall content JSON:
{
  "type": "timer-sticky",
  "pay_button_onclick": "popup_2",     // Opens popup_2 on button click
  "Button text": "Get Started",
  "time": 300
}

{
  "type": "prices-list",
  "pay_button_onclick": "popup_2",     // Same — opens checkout popup
  "button_text": "Get My Plan",
  "period-interval": "day"
}

{
  "type": "stripe-payment-request-button",
  "pay_button_onclick": "popup_2",     // Apple Pay fallback also opens popup
  "oncancel": "#popup_2",             // On cancel → also open checkout popup
  "content": "Subscribe"
}
```

### Configuration Requirements

To enable downsell, set in `window.popups[0]` (checkout popup):
```javascript
{
  id: "popup_2",
  onclose: "popup_3",        // ← Must match downsell popup ID
  onclose_url: "popup_3",    // ← Same value (used for redirect variant)
  content: [...]
}
```

Or via Admin UI: Edit paywall → Select popup_2 screen → Screen Properties → ON CLOSE → "Open popup #popup_3"

---

## 14. Analytics Integration

### AnalyticsManager Class (app.bundle.js)

```javascript
let AnalyticsManager = new analyticsManager();

// Tracks to: Amplitude, Facebook Pixel, TikTok Pixel, Google Analytics, Sentry
AnalyticsManager.logEvent("Quiz finished");
AnalyticsManager.logEvent("Paywall click", { value: 9.99, currency: "USD" });
AnalyticsManager.setUserProperty("email", "user@example.com");
```

### Standard Events

| Event | Trigger |
|-------|---------|
| `PageView` | Page load |
| `Quiz finished` | Last screen completed |
| `CompleteRegistration` | Paywall page load |
| `Paywall click` | Any click on paywall |
| `Paywall Prices visible` | Prices section in viewport |
| `Paywall scroll 1` | 1% scroll |
| `Paywall scroll 50` | 50% scroll |
| `InitiateCheckout` | Checkout popup opened |
| `Paywall Popup open` | Any popup opened |
| `Paywall Popup close` | Any popup closed |
| `Stripe submit` | Payment form submitted |
| `Stripe Error` | Payment failed |

---

## 15. URL Routing & Navigation

### Quiz URLs

```
/{quiz_slug}                    → Loads quiz, shows #screen_1
/{quiz_slug}#screen_5           → Loads quiz, jumps to screen_5
/{quiz_slug}?edit_mode=1        → Editor mode (disables redirects)
```

### Paywall URLs

```
/paywall/{slug}                          → Paywall page
/paywall/{slug}#popup_2                  → Opens checkout popup
/paywall/{slug}#popup_3                  → Opens downsell popup (manual trigger)

/stripe/create-subscription              → Create payment intent
/stripe/pay-finish?auto_redirect=1       → Post-payment redirect
/stripe/check-paid-subscription          → Verify subscription
```

### Hash Navigation (Popup class)

```javascript
// On hashchange event
window.addEventListener('hashchange', function() {
    if (window.location.hash) {
        this._openToHash();  // Opens popup matching hash
    } else {
        this.close(this.targetOpen.selector);
    }
});

// On page load
window.addEventListener('load', function() {
    if (window.location.hash) {
        this._openToHash();
    }
});
```

---

## Appendix: Key File Locations

### JavaScript Files
```
/js/dist/app.bundle.js       - Core framework (Popup, TemplateManager, Analytics)
/js/dist/app.js              - Quiz screen manager (only on quiz pages)
/js/payment-page.js          - Payment forms and popup init (only on paywall)
```

### CSS Files
```
/css/style.min.css           - Main stylesheet (~144KB, minified)
/css/theme-default.css       - Default theme variables (orange/brown)
/css/theme-*.css             - Alternative theme variables
```

### Template Files
```
/templates/screen-content.ejs - Main content block template (3185 lines)
```

### Server Endpoints
```
/paywall/{slug}              - Paywall page
/stripe/*                    - Stripe payment endpoints
/solidgate/*                 - Solidgate endpoints
/{quiz_slug}                 - Quiz page
```

---

## 16. Backend API & Admin Panel

### Admin Panel Architecture

The admin panel at `app.web2wave.com/cabinet` is **server-side rendered (SSR)** — list pages (quizzes, paywalls, prices) are rendered on the server with no XHR/fetch calls for data. The quiz and paywall editors embed the client-site in a cross-origin iframe.

```
┌─────────────────────────────────────────────────────────────────┐
│  ADMIN PANEL (app.web2wave.com)                                  │
│                                                                  │
│  SSR Pages:                                                      │
│    /cabinet                        - Analytics dashboard         │
│    /cabinet/quizzes                - Quiz list (SSR)             │
│    /cabinet/paywalls               - Paywall list (SSR)          │
│    /cabinet/prices                 - Plans & Prices list (SSR)   │
│    /cabinet/experiments            - A/B Tests                   │
│    /cabinet/email-sequences        - Email Sequences             │
│    /cabinet/users                  - Users                       │
│    /cabinet/subscriptions          - Subscriptions               │
│    /cabinet/chargebacks            - Chargebacks                 │
│    /cabinet/exports                - Exports                     │
│    /cabinet/projects/{id}/edit     - Project settings (tabbed)   │
│                                                                  │
│  Editor Pages (embed iframe):                                    │
│    /cabinet/quizzes/{id}/edit      - Quiz editor                 │
│    /cabinet/paywalls/{id}/edit     - Paywall editor              │
│                                                                  │
│  iframe → {custom_domain}/{slug}?edit_mode=1                     │
└─────────────────────────────────────────────────────────────────┘
```

### API Endpoints

**Base URL:** `https://api.web2wave.com/api/{method}`

**Authentication:** All API calls use header `api_key: {project_api_key}`

#### Paywall List
```
GET /cabinet/paywalls/get-paywalls?project_id={project_db_id}
Response: { "{paywall_id}": { "name": "...", "slug": "..." }, ... }
```

#### Plans (Products)
```
GET /api/plan?project_id={project_db_id}&payment_system={stripe|paddle}&test_project_id={project_slug}
Headers: api_key: {api_key}
Response: [
  {
    "id": 13563,
    "project_id": 956,
    "payment_system": "paddle",
    "external_id": "pro_01kbqdf41d1x35yjzmte10c29n",  // Paddle product ID
    "name": "1-Month Subscription with 3-Days Trial",
    "description": null,
    "livemode": true,
    "source_data": { /* full Paddle product JSON */ },
    "created_at": "2025-12-09T05:40:28.000000Z",
    "updated_at": "2025-12-09T05:40:28.000000Z"
  }
]
```

#### Prices
```
GET /api/price?plan_ids={plan_id}&test_project_id={project_slug}
Headers: api_key: {api_key}
Response: [
  {
    "id": 58539,
    "plan_id": 13563,
    "external_id": "pri_01kbqdg223qgk3s3adc2p2k89g",  // Paddle price ID
    "external_code": null,
    "currency": "usd",
    "amount": 100,              // in cents
    "raw_data": { /* full Paddle price JSON */ },
    "period": "month",          // day|week|month|year|lifetime
    "period_interval": 1,
    "trial_period_price": null,
    "trial_free_period_length_in_days": 3,
    "phases": [
      { "amount": 100, "period": "lifetime", "period_interval": 1 },  // trial phase
      { "amount": 2999, "period": "month", "period_interval": 1 }     // recurring phase
    ],
    "adapty": {
      "access_level": "",
      "access_level_android": "",
      "access_level_ios": ""
    },
    "is_skip_send_events": false,
    "is_skip_send_emails": false,
    "double_purchase_behaviour": "default",
    "price_description": "",
    "is_custom_email": false,
    "custom_email_subject": null,
    "custom_email_html": null,
    "payment_descriptor": null,
    "custom_event_name": null,
    "custom_value": null,
    "amount_real": "1.00",
    "discount_percent": 0,
    "amount_real_with_discount": "1.00",
    "price_option_text": null,
    "plan": { /* embedded plan object */ }
  }
]
```

#### Analytics Events
```
POST https://events.api.web2wave.com/api/analytic/user/property_set?event_project_id={project_slug}
Body: { "key": "property_name", "value": "property_value", "user_id": "..." }

POST https://events.api.web2wave.com/api/analytic/user/properties_set_bulk?event_project_id={project_slug}
Body: { "properties": { "key1": "val1", "key2": "val2" }, "user_id": "..." }
```

#### Screenshot Service
```
POST /cabinet/screenshot
Body: { url, paywall_id, type }
```

#### Payment Checkout (Paddle)
```
POST https://checkout-service.paddle.com/transaction-checkout
Body: { items, customer, settings, discount_id }
```

### Payment Systems Supported

| System | Status | Webhook Endpoint |
|--------|--------|-----------------|
| Stripe | ✅ Enabled | `https://{test_domain}.web2wave.com/stripe/webhook` |
| Paddle | ✅ Enabled | `https://{test_domain}.web2wave.com/paddle/webhook` |
| PayPal | Available | - |
| Primer | Available | - |
| Unlimit | Available | - |
| Solidgate | Available | - |
| Cloud Payments | Available | - |
| HubX | Available | - |

---

## 17. Authentication & Session

### Cookie-Based Auth

The admin panel uses Laravel-style cookie authentication:

```
Cookies:
  XSRF-TOKEN=eyJpdiI6...   // Laravel encrypted CSRF token
  user_id={uuid}             // User identifier (e.g., 87d731d7-e973-4b08-9a67-17c4078776f6)
  first_visit={timestamp}    // First visit timestamp

Meta Tags:
  <meta name="csrf-token" content="{token}">     // CSRF token for forms
  <meta name="event-url" content="https://events.api.web2wave.com">  // Analytics API URL
```

### LocalStorage

```javascript
{
  "initial_url": "https://app.web2wave.com/cabinet/quizzes/13274/edit",
  "__HYPER_CONFIG__": {
    "theme": "dark",
    "nav": "vertical",
    "layout": { "mode": "fluid", "position": "fixed" },
    "topbar": { "color": "light" },
    "menu": { "color": "dark" },
    "sidenav": { "size": "default", "user": false }
  },
  "crisp-client/session/{workspace_id}": "session_{uuid}"  // Crisp chat session
}
```

### Window Globals (Admin Pages)

```javascript
window.config = {
  theme: "dark",
  nav: "vertical",
  layout: { mode: "fluid", position: "fixed" },
  topbar: { color: "light" },
  menu: { color: "dark" },
  sidenav: { size: "default", user: false }
};

window.dataLayer = [/* GTM events */];
// GTM Container: GTM-P43R7LZJ
// Sentry DSN: o4507414489858048.ingest.us.sentry.io (project 4508598107504640)
// Crisp Workspace: 8581a59d-e8a7-4a2c-92d9-82ddf464beb0
```

### Third-Party Services (Admin)

| Service | ID/Key |
|---------|--------|
| Google Tag Manager | GTM-P43R7LZJ |
| Sentry | Project 4508598107504640, Key 0ea62047797040a6d366c3cc6e6847b1 |
| Crisp Chat | Workspace 8581a59d-e8a7-4a2c-92d9-82ddf464beb0 |
| Reddit Pixel | a2_h2nlzk2fekqs |
| Cloudflare RUM | Enabled |
| ProductFruits | Enabled (onboarding) |
| diff2html | Enabled (version comparison) |

---

## 18. Project Configuration

### Project Settings Structure

Project settings are managed at `/cabinet/projects/{id}/edit` with tabbed interface:

| Tab | Contents |
|-----|----------|
| General | project_id, title, favicon, theme, default quiz/paywall, timezone, domain, OG tags, legal data, robots.txt |
| Analytics | Meta Pixel, TikTok Pixel, Snap Pixel (with access tokens) |
| Ad Accounts | Ad platform connections |
| Payments | Stripe + Paddle keys (live/test), webhook endpoints, metadata properties, Apple Pay verification |
| Chargebacks | Chargeback settings |
| Deeplinks & Billing | Deep link configuration |
| Emails | Email settings |
| Translations | Multi-language support |
| API & Webhook | API key, webhook URL, webhook events configuration |
| Members | Team member access |

### Project Object (Key Fields)

```javascript
{
  project_id: "airswap",           // Immutable slug, used in URLs and API calls
  db_id: 956,                      // Internal database ID
  title: "PhotoShield",
  theme: "simple-dark",            // One of 29 available themes
  default_quiz: "PhotoShield Web V2 (11655)",
  default_paywall: "PhotoShield Web V1 Paywall (7873)",
  timezone: "UTC",
  main_domain: "go.photoshield.ai",
  test_domain: "airswap.web2wave.com",  // Auto-generated: {project_id}.web2wave.com

  // Legal
  appstore_id: "6741516040",
  company_name: "Allfriends Inc.",
  address: "153 SPRINGDALE WAY REDWOOD CITY, CA 94062",
  legal_country: "US",

  // OG Tags
  og: { title: "", description: "", image: "" },

  // Additional domains supported
  additional_domains: []
}
```

### Available Themes (29 total)

```
astrology-blue, astrology-purple, betterme, brain, cool-blue,
dark-blue-health, dark-green, dark, default, dragon, ferve,
flower-green, flower-simple, gravity, gray, keiki, ketodiet,
light-violet, orange-health, psychology-blue, pulse, simple-dark,
simple, soft-rose, vibrant-lime, warm-sunset, wellness-blue,
windy, yellow-blue
```

### Multi-Project Support

The admin supports multiple projects per account:

```
Projects observed:
  - PhotoShield (ID: 956, slug: airswap)
  - AirSwap (ID: 2448)
  - whoiswho (ID: 2739)
```

---

## 19. Plans & Prices Backend

### Price Table Structure (Admin View)

Columns: `ID | Plan Name | External ID & Lookup Key | Pricing Details | Used in Paywalls | Actions`

### Price Filtering Options

```javascript
{
  project_id: ["956 (PhotoShield)", "2448 (AirSwap)", "2739 (whoiswho)"],
  payment_system: ["stripe", "paddle", "cloud_payments", "paypal", "primer", "hubx", "solidgate", "unlimit"],
  livemode: ["Live", "Test"],
  subscription_filter: ["All", "Has subscriptions", "No subscriptions"],
  paywall_id: [/* full list of paywalls */],
  plan_id: [/* full list of plans */],
  currency: [/* 130+ currencies */],
  period: ["day", "week", "month", "year"],
  status: ["Active", "Deleted"]
}
```

### Pricing Models Observed

| Type | Example | Structure |
|------|---------|-----------|
| Simple recurring | $17.99/month | `amount: 1799, period: "month", period_interval: 1` |
| Trial → recurring | $1 for 3 days → $29.99/month | `phases: [{amount: 100, period: "lifetime"}, {amount: 2999, period: "month"}]`, `trial_free_period_length_in_days: 3` |
| Paid trial → recurring | $1/week → $14.99/week | `phases: [{amount: 100, period: "week"}, {amount: 1499, period: "week"}]` |
| Free trial → recurring | Free 3 days → $5.99/week | `trial_free_period_length_in_days: 3, amount: 599` |
| Lifetime | $1 single payment | `period: "lifetime", period_interval: 1` |
| Stripe intro offer | $4.99/wk → $9.99/wk | `trial_period_price: 499, discount_duration_in_billing_periods: 1` |

### Stripe vs Paddle Price Schema Differences

| Field | Stripe | Paddle |
|-------|--------|--------|
| Intro pricing | `trial_period_price` (cents) + `discount_duration_in_billing_periods` | `phases[]` array with trial + recurring |
| Free trial | `trial_free_period_length_in_days` | `trial_free_period_length_in_days` |
| Discounts | Separate `discounts[]` objects with `external_id`, `percent_off` | Inline in `phases` |
| External IDs | `price_XXX` (Stripe Price ID) | `pri_XXX` (Paddle Price ID) |
| Product IDs | `prod_XXX` (Stripe Product ID) | `pro_XXX` (Paddle Product ID) |

### Discount Object (Stripe-specific)

```javascript
{
  id: 42897,
  project_id: 956,
  payment_system: "stripe",
  external_id: "ku9B6djU",          // Internal discount code
  percent_off: "61.68",
  discount_duration_in_billing_periods: 0,  // 0 = one-time, 1 = first billing period
  raw_data: null,
  price_id: 27764,                  // Links to specific price
  livemode: 1
}
```

### Price Comparison Period (Pre-calculated)

Each price includes `comparsion_period` with pre-calculated amounts for day/week/month/year display:

```javascript
comparsion_period: {
  day:   { type: "day",   amount: 142, amount_real: 1.43, price_split: ["1","43"] },
  week:  { type: "week",  amount: 999, amount_real: 9.99, price_split: ["9","99"] },
  month: { type: "month", amount: 4281, amount_real: 42.81 },
  year:  { type: "year",  amount: 52090, amount_real: 520.91 }
}
// Used by {{price_per_day}}, {{price_per_week}} etc. template variables
```

### Paywall-Price Pivot (Many-to-Many)

Each price in a paywall has a `paywall_price` pivot:

```javascript
paywall_price: {
  paywall_id: 3171,
  price_id: 27474,
  is_active: false,              // Whether this price option is shown
  special_offer_price: null,     // Override price for special offers
  special_offer_text: null,      // Custom text for special offers
  priority: 0,                   // Display order (0 = first)
  paypal_id: null,               // PayPal price link
  after_pay_redirect: { type: 0, id: 0 },  // Per-price redirect
  paypal_price: null
}
```

### Stripe Configuration Fields

```javascript
{
  publishable_key_live: "pk_live_...",
  secret_key_live: "sk_live_...",
  publishable_key_test: "pk_test_...",
  secret_key_test: "sk_test_...",
  automatic_tax: false,
  customer_portal_link: "",       // Stripe or web2wave portal
  payment_descriptor_random_suffix: false,
  metadata_properties: [          // User properties sent to Stripe metadata
    "utm_source", "utm_medium", "utm_campaign",
    "utm_id", "utm_content", "utm_term",
    "placement", "adgroup_id", "creative_id"
  ],
  webhook_endpoint: "https://{test_domain}.web2wave.com/stripe/webhook",
  webhook_events: "customer.*",
  apple_pay_verification: ""      // Contents of apple-developer-merchantid-domain-association
}
```

### Paddle Configuration Fields

```javascript
{
  api_key_live: "pdl_live_apikey_...",
  client_token_live: "live_...",
  webhook_secret_live: "pdl_ntfset_...",
  api_key_test: "",
  client_token_test: "",            // must start with "test_"
  webhook_secret_test: "",          // must start with "pdl_"
  customer_portal_link: "https://customer-portal.paddle.com/cpl_...",
  webhook_endpoint: "https://{test_domain}.web2wave.com/paddle/webhook",
  webhook_events: "All"
}
```

---

## 20. Webhook System

### API & Webhook Configuration

```javascript
{
  api_key: "229fb2a0-882a-4dc5-821f-873d2277de10",  // Per-project API key
  base_url: "https://api.web2wave.com/api/{method}",

  webhook_secret: "5cbb5131-24f7-404b-a58c-f887dc5e0952",  // Sent as Webhooks-Token header
  webhook_url: "https://app.photoshield.ai/api/hooks/w2w_update",

  // Webhook Gateway available for multiple webhooks with filters
  webhook_gateway_portal: null  // Optional
}
```

### Webhook Event Types

| Event | Description | Enabled |
|-------|-------------|---------|
| `User Property` | Every user answer, utm_* tags, user_country_code, user_language | ✅ |
| `Analytics Events` | Every analytics event tracked | ❌ |
| `Subscription updated` | Created, renewed, cancelled, etc. | ❌ |
| `Include User Properties to Subscription updated` | Attach user props to subscription events | ❌ |
| `CompleteRegistration event with User Properties` | Fired when user visits paywall (quiz finished) | ❌ |

### Webhook Filtering

User Property webhooks can be filtered to specific properties:
```
Send only these User Properties (1 property per line):
uploading_photos
email
```

### Webhook Logs

Available via Metabase dashboard:
```
https://web2wave-com.metabaseapp.com/public/dashboard/{dashboard_id}?api_key={api_key}
```

### Webhook Request Format

Each webhook request includes:
- Header: `Webhooks-Token: {webhook_secret}`
- Body: Event-specific JSON payload
- Documentation: https://web2-tfsv.readme.io/reference/webhook-formats

---

## 21. Admin Panel Navigation

### Sidebar Menu Structure

```
├── Analytics               /cabinet
├── UTM report              /cabinet/utm
├── Projects                /cabinet/projects
├── Quizzes & Pages         /cabinet/quizzes
├── Paywalls                /cabinet/paywalls
├── Plans & Prices          /cabinet/prices
├── A/B Tests               /cabinet/experiments
├── Email Sequences         /cabinet/email-sequences
├── Users                   /cabinet/users
├── Subscriptions           /cabinet/subscriptions
├── Chargebacks             /cabinet/chargebacks
├── Paid Ads Financing      /cabinet/paid-ads-financing    [new]
├── Growth Services         /cabinet/growth-services       [new]
├── Exports                 /cabinet/exports
├── Files                   /elfinder
├── Documentation           https://docs.web2wave.com/
└── Billing & Plans         /cabinet/billing/prices
```

### Paywall List View Structure

Each paywall row shows:
```
ID | Version | Name | Language | Pixel Icons | Tags | Preview Image
Slug URL | After payment redirect (Quiz link) | Payment System Icon
Price lines (Live/Test status + price details + subscription count)
Users (24h) count
Actions: Analytics | Edit | Duplicate | Toggle Live/Test | Versions | Delete
```

### Paywall Version History

Available at `/cabinet/paywalls/{id}/histories` — supports diff comparison via diff2html.

### Quiz List View Structure

Quizzes show: ID, Name, Slug, Project, Version, Edit/Delete/Duplicate actions.

### Screenshot Storage

Paywall preview screenshots stored at:
```
https://web2wave-editor-screenshots.nyc3.digitaloceanspaces.com/
  web2wave-editor-screenshots/_screenshots_prod/{project_slug}/paywall_{id}_paywall.png
```

---

## 22. Paywall Editor & Screen Architecture

### Screen Types

A paywall consists of one or more **screens**. Each screen is either:

| Type | JSON `screen_type` | UI Label | Features |
|------|-------------------|----------|----------|
| Normal | `"normal"` | "Type: Normal screen" | Main page content, always visible |
| Popup | `"popup"` | "Type: Popup screen" | Modal overlay, has **ON CLOSE** setting |

### Screen Properties (Admin Editor)

Every screen has:
- **ID** — unique string identifier (e.g., `paywall`, `popup_2`, `popup_3`). Only letters, numbers, underscores, and dashes allowed.
- **Type** — Normal screen or Popup screen
- **📝 INTERNAL NOTE** — admin-only note, not visible to end users

Popup screens additionally have:
- **ON CLOSE** — dropdown controlling behavior when user closes the popup (see Section 13)

### Block Properties (Admin Editor)

Every content block has:
- **TYPE** — dropdown with 65+ block types (see Section 6 for full list)
- **CONTENT** — main content (text, HTML, or structured data depending on type)
- **CONDITIONS** — conditional visibility rules (available on most fields)
- **VISIBILITY** — `show` / `hide`
- **CSS INLINE STYLES** — custom inline CSS for the block
- **CSS CLASS** — custom CSS class names
- **HTML ATTRIBUTES** — custom HTML attributes
- **📝 INTERNAL NOTE** — admin-only note
- **POSITION ON SCREEN** — `On top` / `On bottom` (for sticky blocks like timers)

Some blocks have additional type-specific fields:
- **Timer blocks**: TIME (seconds), ON TIMER FINISHED (None/Open Popup/JavaScript Callback/Redirect to URL), ON PAY BUTTON CLICK, BUTTON TEXT
- **Prices list**: period-interval, button_text, more_button_text, pay_button_onclick, price_content[]
- **Stripe Payment Request**: addApplePayStyling, addApplePayText, oncancel, pay_button_onclick
- **Stripe Checkout Form**: form-mode, form-options (layout, wallets, paymentMethodTypes, terms), form-appearance (theme, labels, variables), Submit Button Text, PayPal_Mode
- **Button-link**: url, content (button text)
- **Image**: src, content (alt text), class
- **Checkout summary**: content (subtitle text)

### Paywall JSON Structure (Full)

```javascript
// window.paywallContent + window.popups together form the complete paywall
// Structure in editor JSON tab is a single array:
[
  {
    "content": [...blocks...],      // Array of content blocks
    "screen_type": "normal",        // or absent (default: normal)
    "id": "paywall",                // Screen ID used in URL hash
    "style": ""                     // Optional screen-level CSS
  },
  {
    "content": [...blocks...],
    "screen_type": "popup",
    "id": "popup_2",
    "onclose": ""                   // "" = do nothing, "popup_3" = open popup, "redirect" = redirect
  },
  {
    "content": [...blocks...],
    "screen_type": "popup",
    "id": "popup_3",
    "style": ""                     // popup_3 has style but no onclose (end of chain)
  }
]
```

### Client-Side Global Variables (Paywall Page)

```javascript
window.paywall           // Paywall metadata: id, slug, payment_system, theme, analytics, after_pay_redirect, etc.
window.paywallContent    // First screen (normal): { content: [...], screen_type, id, style }
window.popups            // Array of popup screens: [{ content, screen_type, id, onclose }, ...]
window.paywall_products  // Object: { product_info: { discounts, comparison_period, product_data: { prices: [...] } }, used_currencies }
window.paywall_prices    // Flat array of price objects (Paddle) or absent (Stripe uses paywall_products)
window.quiz              // Quiz metadata (if quiz exists on same project)
```

### Complete Block Type Catalog (from Editor dropdown, 65+ types)

**Content blocks:** Title, Paragraph, Sub-title, Sub title gray, Image, List, Video, HTML, JS Code, Lottie Animation

**Interactive/Input blocks:** Single choice, Multiple choice, Single choice Images+Label, Single choice Images small, Single choice Images Horizontal, Multiple choice Images, Rate 1-5, Email field, Email popup, Text field, Password field, Number field, Date field, Date 3 Dropdowns, Time field, Time 3 Dropdowns, Weight, Height, Country, Geo Location Select, Range slider, Range 4 variants, Text range slider, Select with sorting, Tinder Like, Checkbox, File Upload, Toggle

**Payment blocks:** Prices list, Button to Pay, Stripe Checkout Form, Stripe Embedded Form, Stripe Wallets Express, Stripe Payment Request, Stripe Address Element, Paddle Form, Primer Form, Hubx Form, Solidgate Checkout Form, PayPal button, Payment Method Selector, Checkout summary, Powered by Stripe, Payment Terms, Terms checkbox, Payments system banners, Button Upsell 1 click, Trial price selector

**Navigation blocks:** Button Next, Button with Link, Button - Normal, Button to After pay, Button Update Subscription, Redirect to URL

**Timer blocks:** Timer, Timer sticked to top, Timer with Promocode

**Review/Social proof:** Review: Expert card, Review: Card with stars, Review: Facebook, Review: Twitter, Slider: Image+Title+Text, Slider: Image+Text, Slider: User reviews, Before&After with Arrow

**Progress/Loading:** Progress Circle, Progress bars, Progress bars cards, Spinner, Typing hint

**Layout:** Container, Columns with blocks, Background Draggable

**Gamification:** Interactive: Spin the Wheel, Interactive: Scratch Discount, Interactive: Signature

**User account:** User Subscription List, User Subscription Cancel Button

**Misc:** Customers joined, Download App Banners, Download App Email Btn, Selected Goals, Translations switcher, FAQ question, Graph, Graph 2 - Beta

---

## 23. Quiz Editor & Screen Architecture

### Quiz Screen Properties (Admin Editor)

Every quiz screen has:
- **ID** — unique string identifier (e.g., `screen_1`, `screen_2`). Used as URL hash fragment.
- **ID FOR ANALYTICS** — dropdown to reassign the screen's analytics identifier. Allows remapping which analytics event this screen corresponds to (useful when reordering screens without breaking analytics).
- **SCREEN SKIP** — controls whether the screen is shown to the user:
  | Option | JSON `screen-skip` | Behavior |
  |--------|--------------------|----------|
  | Don't skip | absent or `"false"` | Screen is shown normally |
  | Skip this screen | `"true"` | Screen is always skipped in navigation |
  | Skip on JS condition | `"js:..."` | Screen is skipped when JS condition evaluates to true |
- **NEXT SCREEN** — controls where navigation goes after this screen:
  | Option | Behavior |
  |--------|----------|
  | Next screen | Sequential — go to next screen in array |
  | Based on answers | Branch based on user's selected answer values |
  | By JS Condition | Custom JS determines next screen |
  | Select screen | Hardcoded jump to a specific screen ID |
- **Progress bar** — `Show progress bar` / `Hide progress bar` (JSON: `progress_bar: "hide"` when hidden, absent when shown)
- **Back arrow** — `Show back arrow` / `Hide back arrow` (JSON: `progress_bar_back: "hide"` when hidden)
- **Progress bar % mode** — controls how progress percentage is displayed:
  | Option | Behavior |
  |--------|----------|
  | Auto % | Automatic percentage based on screen index |
  | Custom % | Manually set percentage value |
  | Show % in section | Show percentage within section group |
  | Hide progress bar | Hide progress bar entirely |
- **Right Icon** — optional icon in the top-right corner:
  | Option | Behavior |
  |--------|----------|
  | Hide Right Icon | No icon (default) |
  | Right Icon – X/Y | Shows step counter (e.g., "3/10") |
  | Right Icon – XX% | Shows percentage |
  | Right Icon – Audio | Shows audio playback icon |
- **Top app bar** — `Show "Top app" bar` / `Hide "Top app" bar` (JSON: `top_bar: "hide"`)
- **Logo** — `Show logo` / `Show logo in center` / `Hide logo`
- **Top app** — `Show Top app` / `Hide Top app`
- **Rating** — `Show Rating` / `Hide Rating`
- **CUSTOM HTML IN TOP BAR** — arbitrary HTML injected into the top navigation bar for this screen
- **INTERNAL NOTE** — admin-only note, not visible to end users

### Screen-Level JSON Properties

```javascript
// Properties that appear at screen level in window.quiz.screens[i]
{
  "id": "screen_1",                  // Required: screen identifier
  "content": [...],                  // Required: array of blocks
  "progress_bar": "hide",           // Optional: hides progress bar
  "progress_bar_back": "hide",      // Optional: hides back arrow
  "top_bar": "hide",                // Optional: hides top app bar
  "screen-skip": "true",           // Optional: skip this screen
  "id_for_analytics": "welcome",   // Optional: analytics ID override
  "class": "custom-class",         // Optional: CSS class
  "style": "background: #fff;",    // Optional: inline styles
  "background_color": "#ffffff",   // Optional: background color
  "background_image": "https://..." // Optional: background image
}
```

### Quiz-Level custom_json

The `window.quiz.custom_json` field stores arbitrary configuration used by the quiz engine:
```javascript
// Example: configures the segmented progress bar to show 5 circles
window.quiz.custom_json = {
  "progress_bar_circles": 5
}
```

### Styling Theme (Editor)

The quiz editor has a STYLING THEME dropdown with 24 built-in themes (separate from project-level themes):
```
Custom theme, Default, Dark, Simple, Simple dark, Professional blue,
Purple dark, Nature green, Ocean blue, Forest green, Coral sunset,
Lavender dream, Steel blue, Mint fresh, Midnight blue, Autumn gold,
Crimson elegance, Emerald luxury, Royal purple, Sunset orange,
Sapphire blue, Rose gold, Charcoal modern, Golden honey, Arctic frost
```
Each theme sets CSS variables. "Custom theme" allows manual CSS variable overrides via "Edit styles" link.

### Block Types — Detailed Schemas (Reverse-Engineered)

#### options (Standard Single Choice)
```javascript
{
  "type": "options",
  "content": "What's your goal?",
  "columns": "1",                             // "1" or "2" column layout
  "options": [
    {
      "image": "https://...",                 // Optional icon/image
      "content": "Lose weight",              // Display text
      "onclick": "nextScreen",               // Action: "nextScreen", screen ID, or JS
      "value": "lose_weight"                 // Stored value
    }
  ],
  "user_property": "goal",                   // Property name for stored value
  "style": "",
  "class": ""
}
```

#### options-multiple (Multiple Choice)
```javascript
// Format 1: Object options with images
{
  "type": "options-multiple",
  "options": [
    { "image": "", "content": "Option text here" },
    { "image": "https://...", "content": "Option with image" }
  ]
}

// Format 2: Plain string options (simplified)
{
  "type": "options-multiple",
  "options": [
    "Streamlined onboarding",
    "Customizable quizzes",
    "Web-based payments"
  ]
}
```
- Requires a separate "Button Next" block on the same screen to advance (unlike `options` which auto-advances on click).
- Both formats are valid — the engine handles both.

#### options-images (Single Choice with Large Images)
```javascript
{
  "type": "options-images",
  "options": [
    {
      "image": "https://cdn.example.com/illustration.svg",  // Large image
      "content": "Answer text",                              // Label below image
      "onclick": ""                                          // Action on select
    }
  ]
}
```

#### options-evaluation (Rate 1-5)
```javascript
{
  "type": "options-evaluation",
  "options": [
    { "content": "1", "onclick": "" },
    { "content": "2", "onclick": "" },
    { "content": "3", "onclick": "" },
    { "content": "4", "onclick": "" },
    { "content": "5", "onclick": "" }
  ],
  "text_left": "Not at all ←",               // Label for low end
  "text_right": "→ Completely",               // Label for high end
  "class": "",
  "style": ""
}
```

#### progress-bars (Progress with Mini-Questions)
```javascript
{
  "type": "progress-bars",
  "options": [                                // Progress step labels
    "Building a custom plan based on your answers",
    "Analyzing your needs and problems"
  ],
  "questions_popups": [                       // Mini question modals shown during loading
    {
      "title": "Do you want to add questions like this?",
      "image": "https://...",                 // Optional illustration
      "options": ["no", "yes"]               // Answer choices
    },
    {
      "title": "Just another sample question. How are you?",
      "image": "",
      "options": ["good", "great"]
    }
  ],
  "duration": "3000",                         // Duration per step in ms (string!)
  "color_gradient": "transparent, var(--empathy-orange-40)",  // Bar gradient
  "list_icon": [],                            // Optional icons for each step
  "show_progress": "",                        // Show/hide progress text
  "on_progress_end": "next-screen"           // Action when complete: "next-screen"
}
```
- Similar to `progress-circle` but renders as horizontal progress bars instead of a circle.
- `questions_popups` use title/image/options format (not question/user_property like progress-circle).
- `on_progress_end: "next-screen"` (note: hyphen, not camelCase `nextScreen`).

#### progress-circle (Progress Circle with Mini-Questions)
```javascript
{
  "type": "progress-circle",
  "content": "Analyzing your profile...",     // Loading text
  "time": "8",                                // Duration in seconds (string!)
  "questions_popups": [                       // Mini yes/no questions shown during loading
    {
      "question": "Do you want personalized tips?",
      "user_property": "wants_tips"           // Stores yes/no
    }
  ],
  "on_progress_end": "nextScreen",           // Action when progress completes
  "stroke": "10",                             // Circle stroke width
  "width": "200",                             // Circle diameter
  "gradient_color_1": "#FF6B35",             // Gradient start color
  "gradient_color_2": "#FF3366",             // Gradient end color
  "style": "",
  "class": ""
}
```
- `questions_popups` format differs from `progress-bars`: uses `question`/`user_property` (not `title`/`options`).

#### spinner (Loading Spinner)
```javascript
{
  "type": "spinner"
}
```
- Minimal block — just renders a loading spinner animation. No configuration needed.
- Often paired with `auto-swiper` on the same screen.

#### auto-swiper (Auto-Scrolling Image+Text Slides)
```javascript
{
  "type": "auto-swiper",
  "Delay in Miliseconds": 3000,               // Auto-scroll interval (NUMBER, not string!)
  "options": [
    {
      "content": "Slide text with <span>HTML</span> support",
      "image": "/img/creating/01.png"          // Slide image
    }
  ],
  "on_progress_end": "next-screen",           // Action after all slides shown
  "css_type": "auto-swiper",                  // CSS variant identifier
  "css_variables": {                          // Per-block CSS variable overrides
    "--type-auto-swiper-reviews-evaluation-descr-color": "#ffffff",
    "--type-auto-swiper-reviews-evaluation-descr-font-size": "18px",
    "--type-auto-swiper-reviews-evaluation-background": "transparent"
  }
}
```
- Note: `auto-swiper` (content slides) vs `auto-swiper-reviews` (review cards with names) — different block types!
- `Delay in Miliseconds` — typo in the key name is intentional (it's how web2wave stores it).

#### auto-swiper-reviews (Auto-Scrolling Reviews)
```javascript
{
  "type": "auto-swiper-reviews",
  "title": "What people say",
  "content": "",
  "options": [
    {
      "image": "https://...",                 // Reviewer avatar
      "content": "Review text here...",       // Review body
      "name": "Reviewer Name"                // Reviewer display name
    }
  ],
  "Delay in Milliseconds": "3000",           // Auto-scroll interval (STRING! Note: correct spelling here)
  "on_progress_end": "",
  "show_on_answer": "",                       // Conditional display based on answer
  "style": "",
  "class": ""
}
```

#### twitter-review (Twitter/X Style Review Card)
```javascript
{
  "type": "twitter-review",
  "name": "Diane",                            // Display name
  "username": "BuildwithJoy",                // @handle
  "image": "https://randomuser.me/api/portraits/women/48.jpg",  // Avatar
  "comment": "Review text for @app #hashtag", // Tweet-style content
  "comment_count": 21,                        // Reply count (number!)
  "retweet_count": 8,                         // Retweet count
  "likes_count": 25                           // Like count
}
```

#### review (Simple Review Card)
```javascript
{
  "type": "review",
  "title": "",                                // Optional title/heading
  "content": "App is cool. It helps me when I'm sad",  // Review text
  "name": "King George"                       // Reviewer name
}
```

#### customers-joined (Social Proof Ticker)
```javascript
{
  "type": "customers-joined",
  "title": "Customers joined today:",         // Header text
  "customers": [                              // Masked email list for animation
    "starryni***@gmail.com",
    "pixelpion***@yahoo.com",
    "lunarwhi***@outlook.com"
  ],
  "style": "color: white;",
  "css_variables": {
    "--type-customers-joined-badge-text-color": "#1a1a1a",
    "--type-customers-joined-badge-background": ""
  }
}
```
- Renders as a scrolling ticker showing "recent signups" for social proof.
- `css_variables` allow per-block styling overrides.

#### graph (Animated Line Graph)
```javascript
{
  "type": "graph",
  "lines_count": "2",                         // "1" or "2" lines
  "wavy_line": false,                         // Enable wavy/organic line style
  "line_1_colors": ["#2BDEB3", "#2BDEB3", "red"],    // [start, middle, end] gradient
  "line_2_colors": ["#F7260E", "#F7E516", "green"],
  "wavy_colors": ["#7d73e3", "#7d73e3", "#7d73e3"],
  "line_1_background": false,                 // Fill area under line 1
  "line_2_background": false,
  "wavy_background": false,
  "graph_direction": "up",                    // "up" or "down" trend
  "axis_x": ["week 1", "week 2", "week 3", "week 4"],  // X-axis labels
  "axis_y": [],                               // Y-axis labels (optional)
  "axis_y_position": "left",                  // "left" or "right"
  "axis_x_color": "#7c7f84",
  "axis_y_color": "#7c7f84",
  "zero_point": "Today",                     // Label at graph origin
  "line_1_point": "no web funnels",          // Legend for line 1
  "line_2_point": "$$$ with web funnels",    // Legend for line 2
  "line_1_text": "",                          // Optional annotation text
  "line_1_text_style": "",
  "line_2_text": "",
  "line_2_text_style": ""
}
```
- Renders an animated SVG graph showing before/after comparison.
- Supports 1 or 2 lines, optional wavy style, gradient colors.

#### email (Email Input)
```javascript
{
  "type": "email",
  "content": "",                              // Label text
  "required": "true",                         // "true" or "false" (string!)
  "isAutofocus": "true",                      // Auto-focus on screen load
  "name": "email",                            // Form field name
  "domains": ["gmail.com", "yahoo.com", "outlook.com"],  // Autocomplete domains
  "placeholder": "Enter your email",
  "style": "",
  "class": ""
}
```

### css_variables Pattern

Multiple block types support a `css_variables` object for per-block CSS variable overrides:
```javascript
{
  "type": "any-block-type",
  "css_variables": {
    "--type-{block-type}-{property}": "value"
  }
}
```
This allows fine-grained styling without global CSS changes. The naming convention follows `--type-{block-type}-{css-property}`.

### Client-Side Global Variables (Quiz Page)

```javascript
window.quiz              // Quiz data: { screens, onBeforeSubmit, custom_json, is_after_pay, language }
window.user_properties   // Object accumulating user answers: { goal: "lose_weight", email: "...", ... }
window.paywall_products  // Present if paywall is linked — product/price data for price displays within quiz
```

### Quiz vs Paywall Screen Architecture Comparison

| Feature | Quiz | Paywall |
|---------|------|---------|
| Screen types | All normal (no popup concept) | Normal + Popup |
| Navigation | Sequential with skip/branch | Hash-based, popup triggers |
| ON CLOSE | N/A | Dropdown on Popup screens |
| SCREEN SKIP | 3 modes (don't skip / always / JS condition) | N/A |
| NEXT SCREEN | 4 modes (next / answers / JS / select) | N/A (button onclick) |
| ID FOR ANALYTICS | Reassignable dropdown | Not present |
| Progress bar | Per-screen show/hide | N/A |
| Top bar customization | CUSTOM HTML IN TOP BAR | N/A |
| Data storage | window.quiz.screens[] | window.paywallContent + window.popups[] |

---

## 24. Subscription Management

### Page URL

```
/cabinet/subscriptions
```

SSR page — all data is server-rendered, no XHR/fetch for subscription data. Only background calls: analytics timezone, Sentry, Crisp.

### Filter Parameters

The subscription list supports extensive filtering via query parameters:

```
/cabinet/subscriptions?from=2026-01-31&to=2026-02-07&project_id=956&payment_system=1&status=active
  &quiz_id=&paywall_id=&search=&price_id=&price_type=upsell&ltv_min=&ltv_max=
  &user_country_code=US&orderby=created_at&experiment_id=&experiment_variant=
  &use_old_analytics=&page=1
  &utm_source[]=tiktok&utm_medium[]=cpc&utm_campaign[]=...&utm_content[]=...&utm_term[]=...
```

| Filter | Type | Values |
|--------|------|--------|
| Dates of subscription | Date range | `from` / `to` (YYYY-MM-DD) |
| Project | Select | Project DB IDs (e.g., `956`=PhotoShield, `2448`=AirSwap, `2739`=whoiswho) |
| Payment system | Select | `""` (All), `0` (Stripe), `1` (Paddle), `3` (PayPal), `4` (Primer) |
| Status | Select | See status table below |
| Quiz ID | Text | Filter by source quiz ID |
| Paywall ID | Text | Filter by paywall ID |
| Search | Text | Free-text search (email, subscription ID, etc.) |
| Price ID | Number | Filter by specific price ID |
| Price Type | Select | `""` (All), `upsell` (Upsell), `not_upsell` (Not upsell) |
| min LTV $ / max LTV $ | Number | LTV range in USD |
| Country | Select | 251 countries (ISO 2-letter codes) |
| UTM Source | Multi-select | Searchable, e.g., `tiktok_w2w_cc_fnl_3_phone`, `fb_web2wave` |
| UTM Medium | Multi-select | e.g., `cpc`, `paid`, `paid_social` |
| UTM Campaign | Multi-select | 57+ campaigns |
| UTM Content | Multi-select | 90+ ad groups |
| UTM Term | Multi-select | 262+ creatives |
| Order by | Select | `created_at` (Created), `updated_at` (Updated), `total_revenue_usd` (LTV $) |
| Experiment ID | Number | Filter by A/B test experiment ID |
| Experiment Variant | Number | Filter by experiment variant |

### Subscription Statuses

| Value | Display | Description |
|-------|---------|-------------|
| `active` | active | Active, recurring subscription |
| `trialing` | trialing | In trial period |
| `cancel_scheduled` | Cancel scheduled | Will cancel at end of current period |
| `canceled` | canceled | Cancelled subscription |
| `past_due` | past_due | Payment failed, retry pending |
| `unpaid` | unpaid | Payment failed, no retry |
| `paused` | paused | Subscription paused |
| `incomplete` | incomplete | Initial payment not completed |
| `incomplete_expired` | incomplete_expired | Incomplete and expired |
| `refunded` | Refunded | Payment refunded |

### Subscription Row Data

Each subscription row displays:

```
┌─────────────────────────────────────────────────────────────────────┐
│ ID: 1759687                                                          │
│ Created: Feb 07, 2026, 09:05:53                                      │
│ Updated: Feb 07, 2026, 09:05:59                                      │
│ [Paddle icon] sub_01kgvnkdy6c6q90y6kc4mkr3wy → Paddle vendor link  │
│                                                                      │
│ User: japerkins1208@gmail.com → /cabinet/users?search=...           │
│ User ID: 556b6bf0-... → Metabase dashboard link                     │
│ Country: 🇺🇸                                                        │
│ UTM: source / medium / campaign / content / term                     │
│                                                                      │
│ Status: trialing | Cancel scheduled                                  │
│ Charges: 1 charges                                                   │
│ LTV: 1 USD                                                          │
│                                                                      │
│ Price: #58539 → /cabinet/prices/58539/edit                           │
│ Price for 3-Days Trial | 1.00 usd / Lifetime                        │
│                                                                      │
│ Paywall: #9530 → /cabinet/paywalls/9530/edit                         │
│   /paywall/protect-2-photo → client link                             │
│ Quiz: #13274 → /cabinet/quizzes/13274/edit                           │
│   /photoshield_photo → client link                                   │
│                                                                      │
│ [▼ Actions menu]                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Subscription Actions (Expandable Menu)

Each subscription row has an expandable actions menu:

| Action | URL/Behavior |
|--------|-------------|
| Invoices | `/cabinet/subscriptions/{sub_id}/invoices` — separate page listing all invoices |
| Refresh LTV & Invoices | AJAX call — recalculates LTV from payment provider |
| Send subscription email | AJAX call — sends subscription confirmation/receipt email |
| Cancel immediately | AJAX call — immediately cancels the subscription with payment provider |

### External Links per Subscription

| Link Target | URL Pattern |
|-------------|------------|
| Paddle subscription | `https://vendors.paddle.com/subscriptions-v2/{paddle_sub_id}` |
| Stripe subscription | `https://dashboard.stripe.com/subscriptions/{stripe_sub_id}` |
| User search | `/cabinet/users?search={email}` |
| Metabase user dashboard | `https://web2wave-com.metabaseapp.com/public/dashboard/{dashboard_id}?user_id={user_uuid}` |
| Price editor | `/cabinet/prices/{price_id}/edit` |
| Paywall editor | `/cabinet/paywalls/{paywall_id}/edit` |
| Quiz editor | `/cabinet/quizzes/{quiz_id}/edit` |
| Client paywall | `https://{domain}/paywall/{slug}` |
| Client quiz | `https://{domain}/{quiz_slug}` |

### Pagination

Server-side pagination with all filter params preserved in URL. Page navigation: "Page N »" links.

---

## 25. Analytics Dashboard

**Page URL**: `/cabinet?project_id={id}&quiz_id=&paywall_id=&quiz_version=&paywall_version=&from={date}&to={date}&utm_source=&utm_medium=&utm_campaign=&utm_content=&utm_term=`

**Architecture**: SSR page with AJAX data loading. Filters rendered server-side, analytics data fetched via parallel POST requests on page load.

### API Endpoints

#### 1. Check Subscription Level
```
GET /cabinet/analytics/check-subscription-level?project_id={id}
```
Response:
```json
{
  "success": true,
  "subscription_level": "pro",       // "pro", "free", etc.
  "api_key": "229fb2a0-...",         // Amplitude API key
  "has_access": false,               // Whether has analytics access
  "user_role": "Owner"               // "Owner", etc.
}
```

#### 2. Project Timezone
```
POST /cabinet/analytics/project-timezone
Body: _token={csrf}&project_id={id}
```
Response:
```json
{
  "success": true,
  "html": "<div class=\"timezone-indicator...\">Timezone: UTC (UTC) - Current time: 09:47</div>",
  "timezone": "UTC"
}
```

#### 3. Get Graphs (Main Analytics API)
```
POST /cabinet/analytics/quiz/get-graphs
Content-Type: application/x-www-form-urlencoded
```
**Common request body parameters** (all functions share these):
```
_token={csrf}
project={project_id}
functions[]={function_name}       // ONE function per request
from={YYYY-MM-DD}
to={YYYY-MM-DD}
payment_system=                   // "" (All), 0 (Stripe), 1 (Paddle), 3 (PayPal)
user_country_code=                // ISO country code or ""
user_platform=                    // "iOS", "Android", "Windows", "Mac", etc. or ""
experiment_id=                    // numeric or ""
experiment_variant=               // numeric or ""
user_property=                    // string or ""
user_property_value=              // string or ""
use_old_analytics=0               // 0 = new attribution model, 1 = old
```

**Note**: The page fires 8 parallel `get-graphs` requests on load, each with a different `functions[]` value.

### Analytics Functions (8 parallel calls)

#### Function 1: `getPeriodStats` — Main funnel metrics
```json
{
  "success": 1,
  "functions": {
    "getPeriodStats": {
      "data": {
        "project_id": "956",
        "users_count": "2988",
        "quizes_started": "1396",
        "paywall_views": "950",
        "initiate_checkouts": "733",
        "payment_initiated": "237",
        "subscriptions": "170",
        "total_revenue": 295.83,
        "canceled_subscriptions": "27",
        "refunded_subscriptions": "5",
        "subscriptions_active": "141",
        "total_refunded": 9.99,
        "total_profit": 285.84,
        "view_to_start_quiz": 46.72,         // % conversion
        "view_to_finish_quiz": 31.79,
        "start_to_finish_quiz": 68.05,
        "view_to_buy": 5.35,
        "paywall_to_initiate_checkout": 77.16,
        "initiate_checkout_to_buy": 21.83,
        "payment_initiated_to_buy": 67.51,
        "paywall_to_buy": 16.84,
        "arpu": 0.099,                        // Average Revenue Per User
        "arppu": 1.849,                        // Average Revenue Per Paying User
        "unique_users_with_subscriptions": "160"
      },
      "dates": {
        "from": "2026-01-31 00:00:00",
        "to": "2026-02-07 23:59:59"
      }
    }
  }
}
```

#### Function 2: `getPreviousPeriodStats` — Same schema as getPeriodStats, for period-over-period comparison
Response wraps in `previous_period` with `previous_period_dates`.

#### Function 3: `totalPeriodRevenue` — Total revenue including renewals
```json
{
  "functions": {
    "totalPeriodRevenue": [
      {"invoices_count": "339", "total_revenue_period": 445.71}
    ]
  }
}
```

#### Function 4: `subscriptionsByDay` — Chart.js time series data
```json
{
  "functions": {
    "subscriptionsByDay": {
      "labels": ["2026-01-31", "2026-02-01", ...],
      "datasets": [
        {"label": "Subscriptions Count", "data": ["27","23","16",...], "borderWidth": 1},
        {"label": "Charged Revenue", "data": [74.92, 52.95, 21.99,...], "borderWidth": 1}
      ]
    }
  }
}
```

#### Function 5: `subscriptionsByPriceId` — Revenue breakdown by price
```json
{
  "functions": {
    "subscriptionsByPriceId": [
      {
        "price_id": 62981,
        "payment_system": "paddle",
        "price_option_text": "1.00 usd / Lifetime",
        "subscription_count": "88",
        "total_revenue_sum": 174.85,
        "LTV": 1.987,
        "LT": 2.023
      }
    ]
  }
}
```

#### Function 6: `subscriptionsByCountry` — Geographic breakdown
```json
{
  "functions": {
    "subscriptionsByCountry": [
      {"user_country_code": "US", "subscription_count": "77", "total_revenue_sum": 190.85},
      {"user_country_code": "PL", "subscription_count": "1", "total_revenue_sum": 0}
    ]
  }
}
```

#### Function 7: `subscriptionsByStatus` — Status distribution
```json
{
  "functions": {
    "subscriptionsByStatus": [
      {"status": "past_due", "subscription_count": "63"},
      {"status": "trialing", "subscription_count": "63"},
      {"status": "canceled", "subscription_count": "29"},
      {"status": "active", "subscription_count": "15"}
    ]
  }
}
```

#### Function 8: `getPlatformAverageStats` — Platform-wide benchmarks for comparison
```json
{
  "functions": {
    "getPlatformAverageStats": {
      "view_to_buy": 1.46,
      "paywall_to_buy": 7.31,
      "view_to_start_quiz": 45.86,
      "view_to_finish_quiz": 21.20,
      "start_to_finish_quiz": 48.63,
      "paywall_to_initiate_checkout": 41.89,
      "payment_initiated_to_buy": null,
      "initiate_checkout_to_buy": 19.72,
      "arpu": 0.395,
      "arppu": 28.20
    }
  }
}
```

### Funnel Metrics Explained

```
┌─────────────────────┐
│  Users (page views)  │ ← users_count
├─────────────────────┤
│  Quiz Started        │ ← quizes_started       (view_to_start_quiz %)
├─────────────────────┤
│  Quiz Finished       │                         (start_to_finish_quiz %)
│  = Paywall Views     │ ← paywall_views         (view_to_finish_quiz %)
├─────────────────────┤
│  Initiate Checkout   │ ← initiate_checkouts    (paywall_to_initiate_checkout %)
├─────────────────────┤
│  Payment Initiated   │ ← payment_initiated     (initiate_checkout_to_buy %)
├─────────────────────┤
│  Subscriptions       │ ← subscriptions         (payment_initiated_to_buy %)
└─────────────────────┘                          (view_to_buy % = end-to-end)
```

### Filter Parameters

| Filter | HTML name | Type | Values |
|--------|-----------|------|--------|
| Project | `project_id` | select | `{id}` → project name |
| Payment system | `payment_system` | select | `""` (All), `0` (Stripe), `1` (Paddle), `3` (PayPal) |
| Quiz | `quiz_id` | multi-select (searchable) | `{id}` → `"{name} /{slug} #{id}"` |
| Quiz version | `quiz_version[]` | multi-select (searchable) | Dynamic (loaded per quiz) |
| Paywall | `paywall_id` | multi-select (searchable) | `{id}` → `"{name} /{slug} #{id}"` |
| Paywall version | `paywall_version[]` | multi-select (searchable) | Dynamic (loaded per paywall) |
| UTM Source | `utm_source[]` | multi-select (searchable) | Dynamic values from tracked data |
| UTM Medium | `utm_medium[]` | multi-select (searchable) | Dynamic values from tracked data |
| UTM Campaign | `utm_campaign[]` | multi-select (searchable) | Dynamic values from tracked data |
| UTM Content | `utm_content[]` | multi-select (searchable) | Dynamic values from tracked data |
| UTM Term | `utm_term[]` | multi-select (searchable) | Dynamic values from tracked data |
| Country | `user_country_code` | select | `""` (All), ISO codes (251 countries) |
| Platform | `user_platform` | select | `""` (All), `iOS`, `Android`, `Windows`, `Mac`, `iPhone`, `Linux armv8l`, `Unknown`, etc. |
| Experiment ID | `experiment_id` | number input | Experiment ID |
| Experiment Variant | `experiment_variant` | number input | Variant number |
| User Property | `user_property` | text input | Custom property name |
| Property Value | `user_property_value` | text input | Custom property value |
| Old attribution | `use_old_analytics` | checkbox | `0` (new) / `1` (old) |
| Dates | `from`, `to` | date inputs | `YYYY-MM-DD` |

### Attribution Models

The analytics page supports two attribution models controlled by the `use_old_analytics` flag:
- **New model (default, `0`)**: Uses fixed UTM tags recorded per every event and subscription
- **Old model (`1`)**: Uses UTM tags from User Properties that can be changed later

Note: New attribution data is available since May 17th (per UI tooltip).

### Key Architecture Notes

1. **Single API endpoint, multiple functions**: All graph data comes from `POST /cabinet/analytics/quiz/get-graphs` with different `functions[]` values
2. **Parallel loading**: 8 requests fire simultaneously on page load for performance
3. **Chart.js integration**: `subscriptionsByDay` returns data in Chart.js-compatible format (`labels` + `datasets` with `borderWidth`)
4. **Platform benchmarks**: `getPlatformAverageStats` provides web2wave platform-wide averages for comparison against your project's metrics
5. **Period comparison**: `getPreviousPeriodStats` auto-calculates the previous period of equal length for delta display
6. **Amplitude integration**: `check-subscription-level` returns an Amplitude `api_key` — analytics may also be viewable in Amplitude for "pro" users

---

## 26. Quiz Creation Form

**Page URL**: `/cabinet/quizzes/create`

**Architecture**: SSR form. Submits as standard form POST. Has 3 tabs: Settings (main form), JSON (raw screens JSON editor), Editor (visual screen editor — opens after save).

### Form Fields

| Field | HTML name | Type | Default | Notes |
|-------|-----------|------|---------|-------|
| Action | `action` | hidden | `"save"` | |
| Project | `project_id` | select | First project | |
| URL (slug) | `slug` | hidden | `"default"` | Auto-generated from name |
| Tags | `tags` | text | `""` | Comma-separated |
| Language | `language` | select | `"en"` | 41 languages (ISO codes) |
| Countries | `countries` / `countries[]` | hidden + multi-select | `""` | Target countries |
| Source Quiz | `source_quiz` | select | `""` (None) | Clone/translate from existing quiz |
| Auto Language Detection | `auto_languages` | select | `"0"` | `0`=No redirect, `1`=By language, `2`=By country |
| Quiz Name | `name` | text (required) | `""` | |
| After Quiz Go To | `paywall_id` | select | `"0"` (Default /paywall) | Links to paywall by ID |
| Templates Version | `templates_version` | select | `"2"` | `1`=Version 1, `2`=Version 2 |
| Logo | `settings[upload_logo]` | file | | |
| Logo Style | `settings[logo_style]` | text | `""` | CSS styling for logo |
| Meta Pixel enabled | `enable_meta_pixel` | checkbox | off | |
| Meta Pixel ID | `analytics[meta_pixel_id]` | text | `""` | |
| Meta Access Token | `analytics[facebook_access_token]` | text | `""` | |
| TikTok Pixel enabled | `enable_tiktok_pixel` | checkbox | off | |
| TikTok Pixel ID | `analytics[tiktok_pixel_id]` | text | `""` | |
| TikTok Access Token | `analytics[tiktok_access_token]` | text | `""` | |
| Snapchat Pixel enabled | `enable_snap_pixel` | checkbox | off | |
| Snapchat Pixel ID | `analytics[snap_pixel_id]` | text | `""` | |
| Snapchat Access Token | `analytics[snap_access_token]` | text | `""` | |
| HTML to Head | `custom_head_html` | textarea | `""` | Injected into `<head>` |
| onBeforeSubmit JS | `custom_js[on_before_submit]` | textarea | `""` | Custom JS before quiz finish |
| Custom JSON Config | `custom_js[custom_json]` | textarea | `""` | Maps to `window.quiz.custom_json` |
| Disable Cookies | `no_cookie` | hidden | `"0"` | `0`=cookies enabled, `1`=disabled |
| Page Title (OG) | `og[title]` | text | `""` | Open Graph title |
| Page Description (OG) | `og[description]` | textarea | `""` | Open Graph description |
| Page Preview Image (OG) | `og[upload]` | file | | 1200x630px recommended |
| Favicon | `favicon_upload` | file | | 32x32 or 16x16px |
| Screens JSON | `screens` | textarea | Default template | Full quiz screens array |
| CSS Variables | `css_variables_object` | hidden | Full theme object | JSON string |

### Custom JSON Config (Built-in Properties)

The Custom JSON section has a table editor with pre-defined properties:

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `PREFILL_ANSWERS` | Boolean | disabled | Pre-fill quiz answers |
| `SCREENS_SPEED` | Number | `100` | Animation speed for screen transitions |
| `AUDIO` | String | `""` | Background audio URL + header icon |
| `PROGRESS_BAR_CIRCLES` | Number | `0` | Number of progress indicator circles |
| `SCROLL_TOP` | Boolean | disabled | Auto-scroll to top on screen change |

### Supported Languages (41)

```
en, af, ar, bg, ca, zh-CN, zh-TW, cs, hr, da, nl, et, fi, fr, de, el, he, hu, hi,
it, ja, kk, ko, lt, lv, no, fa, pl, pt, pt-BR, ro, ru, sr, sk, es, sv, tl, tr, th, uk, vi
```

### CSS Variables Object (Complete Theming System)

The `css_variables_object` contains **~800+ CSS custom properties** covering every block type. Structure:

```
Global variables:
  --button-background, --button-color, --primary-color
  --text-primary, --text-secondary, --header-background
  --primary-background, --progress, --progress-track
  --back-button-color, --light-background, --active-element
  --border-color, --header-text-align, --header-text-primary

Per-block-type variables (pattern: --type-{block-type}-{property}):
  --type-button-*           (30+ vars: border-radius, background, color, container-*, font-*)
  --type-title-*            (15+ vars)
  --type-answer-hint-*      (20+ vars)
  --type-auto-swiper-*      (50+ vars: reviews-evaluation-*, container-*)
  --type-block-back-time-counter-* (30+ vars)
  --type-checkout-summary-* (30+ vars)
  --type-customers-joined-* (20+ vars)
  --type-dimension-input-*  (30+ vars)
  --type-download-app-banners-* (15+ vars)
  --type-file-upload-*      (25+ vars)
  --type-image-*            (12+ vars)
  --type-input-*            (25+ vars: form-input-*, error-message-*)
  --type-list-*             (12+ vars)
  --type-options-*          (40+ vars: descr-*, multiple-*, evaluation-*, images-*, vertical-*)
  --type-paddle-form-*      (5+ vars)
  --type-paragraph-*        (12+ vars)
  --type-payment-accordion-* (40+ vars)
  --type-payment-terms-*    (18+ vars)
  --type-paywall-selector-* (25+ vars)
  --type-personalization-block-* (18+ vars)
  --type-popup-email-*      (35+ vars)
  --type-powered-stripe-*   (12+ vars)
  --type-prices-list-*      (60+ vars: card-*, inner-*, data-*, price-*)
  --type-progress-bars-*    (30+ vars: popup-*)
  --type-progress-circle-*  (25+ vars: popup-*)
  --type-range-slider-*     (30+ vars)
  --type-review-*           (50+ vars: card-*, fb-*)
  --type-safe-checkout-banners-* (18+ vars)
  --type-sale-timer-*       (30+ vars)
  --type-select-autocomplete-* (20+ vars)
  --type-send-download-link-* (15+ vars)
  --type-slider-results-*   (12+ vars)
  --type-spinner-*          (8+ vars)
  --type-stripe-form-*      (35+ vars: submit-button-*, email-*, address-element-*)
  --type-sub-title-*        (10+ vars)
  --type-sub-title-gray-*   (10+ vars)
  --type-subscriptions-list-* (60+ vars: status-*, option-*, section-*)
  --type-timer-sticky-*     (25+ vars)
  --type-tos-check-*        (25+ vars)
  --type-twitter-review-*   (25+ vars)
  --type-video-*            (10+ vars)
  --type-scratch-discount-* (10+ vars)
  --type-signature-*        (12+ vars)
  --type-spin-wheel-*       (15+ vars)
```

Each variable follows the pattern: `--type-{block}-{element}-{css-property}`

Container variables (`--type-{block}-container-*`) are universal across all blocks: `background`, `padding`, `margin`, `border`, `border-radius`.

### Key Architecture Notes

1. **Paywall linking**: `paywall_id` dropdown shows `"Default /paywall"` (ID=0) plus all paywalls for the project: `"{name} /{slug} #{id}"`
2. **Quiz cloning**: `source_quiz` allows creating a copy/translation of an existing quiz
3. **Auto language redirect**: Requires 'Advanced' plan. Redirects users based on browser language or GeoIP country to translated quiz versions
4. **Templates versioning**: Two versions of the rendering engine (v1 legacy, v2 current default)
5. **Three pixel integrations**: Meta (Facebook), TikTok, Snapchat — each with pixel ID + access token for server-side events
6. **CSS Variables are the theming backbone**: The ~800+ variable object is the single source of truth for visual customization, covering every block type down to individual element properties

---

## Appendix: Project Files in Repository

```
web2wave/
├── WEB2WAVE_ARCHITECTURE.md       - This document
├── WEB2WAVE_DOWNSELL_ANALYSIS.md  - Detailed downsell analysis
├── web2wave-app.bundle.js         - Core framework (8109 lines)
├── web2wave-app.js                - Quiz engine (~3700 lines)
├── web2wave-payment-page.js       - Payment page (4407 lines)
├── web2wave-screen-content-template.ejs  - EJS template (3185 lines)
├── web2wave-style.min.css         - Main stylesheet (144KB)
├── web2wave-theme-default.css     - Default theme (32 lines)
└── web2wave-theme-cool-blue.css   - Blue theme (24 lines)
```

---

## 27. Complete Block JSON Schemas

> **Source**: Extracted from `window.availableBlockProperties`, `window.blocksPropertiesConfig`, and default JSON generated by `window.addBlock()` in the quiz editor (quiz ID 3555).

### 27.1 Block Architecture

Every block in a screen's `content[]` array follows this pattern:

```javascript
{
  "type": "block-type-name",    // Required - identifies the block type
  // Block-specific properties...
  // Common optional properties:
  "show_on_answer": "",          // Conditional visibility based on user answers
  "visible": "",                 // "" = show, "hide" = hidden
  "answers_alignment": "",       // "" = top, "bottom" = bottom of screen
  "style": "",                   // Inline CSS styles
  "class": "",                   // CSS class names
  "attributes": "",              // HTML attributes
  "css_variables": {},           // Block-level CSS variable overrides
  "📝 Internal note": ""        // Editor-only note, not rendered
}
```

### 27.2 Editor Configuration Objects

The admin panel exposes two key configuration objects:

**`window.availableBlockProperties`** — Maps each block type to its metadata:
```javascript
{
  "block-type": {
    title: "UI Display Name",
    category: "Content|Questions|Structures|Paywall|Loaders",
    "icon-class": "uil-icon-name",        // UnoCSS icon class
    properties: ["prop1", "prop2", ...],   // Ordered list of editable properties
    css_type: "other-type",                // Optional: inherit CSS from another type
    maxCount: 1,                           // Optional: max instances per screen
    cannotChangeType: true,                // Optional: locks type dropdown
    hidden: true                           // Optional: hidden from block picker
  }
}
```

**`window.blocksPropertiesConfig`** — Defines each property's editor UI:
```javascript
{
  "property-name": {
    title: "Display Label",           // false = use value labels only
    type: "text|number|textarea|select|checkbox|multiselect|array",
    values: { "value": "label" },     // Enum options for select/radio
    placeholder: "hint text",
    show_on_property: "other_prop",   // Conditional display
    show_on_property_value: "value"   // Show when other_prop == value
  }
}
```

### 27.3 Interactive Blocks

#### Scratch Discount (`scratch-discount`)
```json
{
  "type": "scratch-discount",
  "scratch_image": "/img/scratch-card-surface.png",
  "scratch_color": "#FFD700",
  "reveal_text": "60% off your subscription",
  "on_end": "next-screen",
  "css_variables": {
    "--type-scratch-discount-max-width": "300px",
    "--type-scratch-discount-height": "300px"
  }
}
```
`on_end` values: `"next-screen"` | `"undisable"` (enable Next button) | `"nothing"`

#### Signature (`signature`)
```json
{
  "type": "signature",
  "required": "true",
  "name": "signature"
}
```
`name` stores the drawn signature as a user property/variable.

#### Spin the Wheel (`spin-wheel`)
```json
{
  "type": "spin-wheel",
  "segment_1": "12 weeks free",
  "segment_2": "No prize",
  "segment_3": "50% off",
  "segment_4": "10% off",
  "segment_5": "1 month free",
  "segment_6": "x1 spin Try again",
  "selected_segment": "3",
  "button_text": "Spin",
  "on_end": "next-screen",
  "hide_button_on_spin": "true"
}
```
`selected_segment`: 1-6, determines which segment wins. `on_end`: same values as scratch-discount.

### 27.4 Tinder-Like (`liking`)
```json
{
  "type": "liking",
  "options": [
    { "image": "/img/like-block/04.png" },
    { "image": "/img/like-block/03.png" }
  ],
  "image_left": { "image": "/img/like-block/bottom_bar.png" },
  "image_right": { "image": "/img/like-block/bottom_bar.png" },
  "text_left": "Nope",
  "text_right": "Like"
}
```

### 27.5 Container & Toggle

#### Container (`container`)
```json
{
  "type": "container",
  "columns": "1",
  "horizontal_spacing": "16px",
  "vertical_spacing": "16px",
  "width": "100%",
  "content": [
    { "type": "title", "content": "Container Title" },
    { "type": "toggle", "label": "Remind me", "name": "reminder", "default": "false" }
  ]
}
```
`columns`: "1"-"4". `content[]` supports nested blocks of any type. `cannotChangeType: true` — once created, type cannot be changed.

#### Toggle (`toggle`)
```json
{
  "type": "toggle",
  "label": "Remind me before trial ends",
  "name": "trial_reminder",
  "default": "false",
  "js_callback": ""
}
```
`default`: `"false"` (unchecked) | `"true"` (checked). `js_callback`: `function(checked, name) { ... }`

### 27.6 Graphs

#### Graph v1 (`graph`)
```json
{
  "type": "graph",
  "lines_count": "2",
  "graph_direction": "up",
  "wavy_line": false,
  "line_1_colors": ["#F7260E", "#F7E516", "#2BDEB3"],
  "line_2_colors": ["#2BDEB3", "#2BDEB3", "#2BDEB3"],
  "wavy_colors": ["#7d73e3", "#7d73e3", "#7d73e3"],
  "line_1_background": false,
  "line_2_background": false,
  "wavy_background": false,
  "axis_x": ["week 1", "week 2", "week 3", "week 4"],
  "axis_y": ["week 1", "week 2", "week 3", "week 4"],
  "axis_y_position": "left",
  "axis_x_color": "#7c7f84",
  "axis_y_color": "#7c7f84",
  "zero_point": "0 st",
  "line_1_point": "Goal <div>1 st</div>",
  "line_2_point": "Goal <div>2 st</div>",
  "line_1_text": "",
  "line_1_text_style": "",
  "line_2_text": "",
  "line_2_text_style": ""
}
```
`lines_count`: `"1"` | `"2"` | `"2_wavy"`. `graph_direction`: `"up"` | `"down"`. Colors are 3-element gradient arrays [start, mid, end].

#### Graph v2 (`graph-new`)
```json
{
  "type": "graph-new",
  "set_lines": "top_down top_down",
  "top_down_1_colors": ["#7d73e3", "#F7E516", "#2BDEB3"],
  "top_down_2_colors": ["#F7260E", "#F7E516", "#2BDEB3"],
  "down_top_1_colors": ["#2BDEB3", "#2BDEB3", "#2BDEB3"],
  "down_top_2_colors": ["#2BDEB3", "#2BDEB3", "#7d73e3"],
  "top_wavy_colors": ["#7d73e3", "#7d73e3", "#7d73e3"],
  "top_down_1_background": false,
  "top_down_2_background": false,
  "down_top_1_background": false,
  "down_top_2_background": false,
  "top_wavy_background": false,
  "axis_x": ["week 1", "week 2", "week 3", "week 4"],
  "axis_y": ["week 1", "week 2", "week 3", "week 4"],
  "axis_y_position": "left",
  "axis_x_color": "#7c7f84",
  "axis_y_color": "#7c7f84",
  "top_zero_point": "0 st",
  "down_zero_point": "00 st",
  "top_line_1_point": "Go down 1 point",
  "top_line_2_point": "Go down 2 point",
  "down_line_1_point": "Go up 1 point",
  "down_line_2_point": "Go up 2 point"
}
```
`set_lines` options: `"top_down"`, `"top_down top_wavy"`, `"top_down top_down"`, `"down_top"`, `"down_top down_top"`, `"down_top down_top top_down top_down"`, etc. More flexible than v1 — supports up to 4 directional lines + wavy.

### 27.7 Measurement Inputs

#### Weight (`weight`)
```json
{
  "type": "weight",
  "second": "true",
  "min_kg": "40",
  "min_lbs": "80",
  "max_kg": "200",
  "max_lbs": "440",
  "tab_text_style": "short"
}
```
`second`: `"true"` = show both metric/imperial tabs. `tab_text_style`: `"short"` (kg/lbs) or default (kilogram/pound).

#### Height (`height`)
```json
{
  "type": "height",
  "min_cm": "100",
  "max_cm": "230",
  "min_ft": "3",
  "max_ft": "7",
  "min_in": "0",
  "max_in": "7",
  "second": "true",
  "tab_text_style": "short"
}
```

### 27.8 Timers

#### Timer (`block-back-time-counter`)
```json
{
  "type": "block-back-time-counter",
  "content": "This offer is available within ",
  "time": 300,
  "on_timer_end_action": "",
  "on_timer_end_popup_id": "",
  "on_timer_end_js_callback": "",
  "on_timer_end_redirect_url": "/paywall/another-paywall?user_id={user_id}"
}
```
`time`: seconds. `on_timer_end_action`: `""` (none) | `"open_popup"` | `"js_callback"` | `"redirect"`.

#### Sale Timer with Promocode (`sale-timer`)
```json
{
  "type": "sale-timer",
  "sale_old": "31%",
  "sale": "61%",
  "user_old": "Newcomer_jul24",
  "user": "lastcall_jul24",
  "time": "300",
  "on_timer_end_redirect_url": "/paywall/another-paywall?user_id={user_id}"
}
```
Displays sale percentage change. `user_old`/`user` are promotion code names.

#### Sticky Timer (`timer-sticky`)
```json
{
  "type": "timer-sticky",
  "content": "Discount available",
  "time": 300,
  "pay_button_onclick": "",
  "Button text": "Get my plan",
  "on_timer_end_redirect_url": "/paywall/another-paywall?user_id={user_id}"
}
```

### 27.9 Payment & Checkout Blocks

#### Prices List (`prices-list`)
```json
{
  "type": "prices-list",
  "period-interval": "day",
  "comparison-period": "day",
  "list_position": "",
  "selected_price": "1",
  "more_button_text": "Learn more",
  "button_text": "Get My Plan",
  "pay_button_onclick": "",
  "price_content": [
    "&#9889; Instant access to your plan",
    "&#128077; 27k + 5-star reviews"
  ],
  "prices_override": [
    {
      "title": "Price 1",
      "price_old": "$39.99",
      "price_with_period": "$0.99 per 1 month",
      "price_comparison_amount": "9.99",
      "price_comparison_period": "per month",
      "special_offer": "",
      "content": "",
      "bottom_label": "",
      "old_daily_price": "",
      "top_label": "",
      "image": "",
      "checkout_discount_label": "",
      "price_url": "",
      "apple_pay_subscription_label": ""
    }
  ]
}
```
`list_position`: `""` (horizontal) | `"vertical"`. `comparison-period`: `"day"` | `"week"` | `"month"`. `selected_price`: 0-indexed string. `price_url` links to a specific paywall slug per price.

#### Payment Accordion (`payment-accordion`)
```json
{
  "type": "payment-accordion",
  "options": [
    {
      "type": "stripe-payment-request-button",
      "title": "",
      "image": "/img/paywall/applepay.png",
      "list": [],
      "stripe-payment-request-button": {
        "content": "Continue with payment",
        "addApplePayStyling": "black",
        "addApplePayText": "Continue with",
        "payment_failed_actions": [{ "error_code": ["card_error"], "action": "open_popup", "popup_id": "" }]
      },
      "text_down": "Your payment information is secure"
    },
    {
      "type": "paypal",
      "title": "",
      "image": "/img/paywall/paypal.webp",
      "list": ["Fast, convenient payment option"],
      "paypal_settings": {},
      "text_down": "Secure with SSL/TLS encryption"
    },
    {
      "type": "card",
      "title": "",
      "image": "/img/paywall/cards.webp",
      "list": [],
      "stripe-form": {
        "add_email_field": "true",
        "form-mode": "elements-intent",
        "form-options": { "layout": { "type": "tabs" }, "wallets": { "applePay": "never" } },
        "form-appearance": { "theme": "stripe", "labels": "floating", "variables": {} },
        "Submit Button Text": "Confirm purchase",
        "payment_failed_actions": []
      },
      "text_down": "Secure with SSL/TLS encryption"
    }
  ]
}
```

#### Express Checkout (`express-checkout`)
```json
{
  "type": "express-checkout",
  "Fallback Button Text": "Claim my plan",
  "Other payment methods Button Text": "Continue with other payment methods",
  "pay_button_onclick": "payment-form",
  "apple_pay_product_info": "hide",
  "options": {
    "buttonType": { "applePay": "subscribe", "googlePay": "subscribe", "paypal": "checkout" },
    "buttonHeight": 55,
    "buttonTheme": { "applePay": "black", "googlePay": "black", "paypal": "gold" },
    "layout": { "maxColumns": 1, "maxRows": 2, "overflow": "auto" },
    "paymentMethods": { "applePay": "always", "paypal": "auto", "amazonPay": "never", "googlePay": "auto", "link": "auto" }
  },
  "payment_failed_actions": [{ "error_code": ["card_error", "insufficient_funds"], "action": "open_popup", "popup_id": "" }]
}
```
`maxCount: 1` — only one per screen. `paymentMethods` values: `"always"` | `"auto"` | `"never"`.

#### Stripe Form (`stripe-form`)
```json
{
  "type": "stripe-form",
  "add_email_field": "true",
  "add_name_field": "",
  "form-mode": "elements-intent",
  "form-options": {
    "layout": { "type": "tabs", "defaultCollapsed": false, "radios": true, "spacedAccordionItems": true },
    "wallets": { "applePay": "never", "googlePay": "never", "paypal": "never" },
    "paymentMethodTypes": ["card"],
    "add_link_payment": "",
    "terms": { "card": "never", "applePay": "never", "paypal": "never", "cashapp": "never" }
  },
  "form-appearance": {
    "theme": "stripe",
    "labels": "floating",
    "variables": {
      "colorPrimaryText": "#262626",
      "colorPrimary": "#0570de",
      "colorBackground": "#ffffff",
      "colorText": "#30313d",
      "colorDanger": "#df1b41",
      "fontFamily": "Ideal Sans, system-ui, sans-serif",
      "spacingUnit": "2px",
      "borderRadius": "4px"
    }
  },
  "PayPal_Mode": "PayPal Button",
  "Submit Button Text": "Confirm purchase",
  "payment_failed_actions": [{ "error_code": ["card_error"], "action": "open_popup", "popup_id": "" }]
}
```
`form-mode`: `"checkout-popup"` (Stripe Checkout) | `"elements-intent"` (Stripe Elements). `layout.type`: `"tabs"` | `"accordion"`. `maxCount: 1`.

#### Checkout Summary (`checkout-summary`)
```json
{
  "type": "checkout-summary",
  "content": "30 days moneyback guarantee. Cancel anytime.",
  "original_price_text": "Original price",
  "discount_text": "",
  "total_text": "Total:"
}
```

#### Upsell 1-Click (`one-click-pay-button`)
```json
{
  "type": "one-click-pay-button",
  "price_id": "selected",
  "paypal_price_id": "selected",
  "label": "Buy with 1 click",
  "success_message": "Thank you, your purchase was successful.",
  "success_message_type": "overlay",
  "success_message_seconds": "1",
  "upsell_failed_action": "",
  "show_loading_overlay": "",
  "css_variables": { "--type-button-position": "static" }
}
```
`price_id`: `"selected"` (from prices-list) or specific Stripe price ID. `success_message_type`: `"toast"` | `"overlay"`.

### 27.10 Subscription Management

#### Update Subscription (`update-subscription-button`)
```json
{
  "type": "update-subscription-button",
  "price_id": "selected",
  "subscription_id": "{subscription_id}",
  "label": "Update Subscription",
  "success_action": "next_screen",
  "success_action_url": "",
  "success_message": "Your subscription has been updated successfully.",
  "success_message_type": "overlay",
  "success_message_seconds": "1",
  "css_variables": { "--type-button-position": "static" }
}
```

#### Cancel Subscription (`cancel-subscription-button`)
```json
{
  "type": "cancel-subscription-button",
  "content": "Cancel subscription",
  "subscription_id": "{subscription_id}",
  "cancel_at_period_end": "",
  "cancel_success_action": "default",
  "cancel_success_js_callback": "",
  "cancel_success_url": ""
}
```
`cancel_at_period_end`: `""` (end of period) | `"immediate"`. `cancel_success_action`: `"default"` (next screen + reload) | `"js_callback"` | `"url"`.

### 27.11 Paywall/Content Blocks

#### Trial Price Selector (`paywall-selector`)
```json
{
  "type": "paywall-selector",
  "content": "This option will help us support those who need to select the lowest trial prices!",
  "selected_index": 2,
  "options": [
    { "content": "$0", "paywall_slug": "" },
    { "content": "$1", "paywall_slug": "" },
    { "content": "$8.99", "paywall_slug": "" }
  ]
}
```
`paywall_slug`: redirects to a different paywall when this option is selected.

#### Before/After Animated (`before-after-animated`)
```json
{
  "type": "before-after-animated",
  "show-condition": "function(user_properties){return true;}",
  "content": {
    "before_text": "Now",
    "after_text": "Your Goal",
    "arrow_image": "/projects/momslab/paywall-arrow.svg",
    "before_image": "/projects/momslab/quiz-mom.png",
    "after_image": "/projects/momslab/quiz-girl2.png"
  }
}
```

#### Selected Goals / Personalization (`personalization-block`)
```json
{
  "type": "personalization-block",
  "blocks": [
    { "icon": "/projects/momslab/paywall-plan-icon1.svg", "text": "Goal", "option": "{goal}" },
    { "icon": "/projects/momslab/paywall-plan-icon2.svg", "text": "Target weight", "option": "{target_weight}kg" }
  ]
}
```
`{variable}` syntax pulls from user properties set during quiz.

### 27.12 Social Proof & Reviews

#### Twitter Review (`twitter-review`)
```json
{
  "type": "twitter-review",
  "name": "Diane",
  "username": "BuildwithJoy",
  "image": "https://randomuser.me/api/portraits/women/51.jpg",
  "comment": "I am obsessed with @app...",
  "comment_count": 12,
  "retweet_count": 5,
  "likes_count": 11
}
```

#### Customers Joined (`customers-joined`)
```json
{
  "type": "customers-joined",
  "title": "Customers joined today:",
  "customers": [
    "starryni***@gmail.com",
    "pixelpion***@yahoo.com"
  ]
}
```

### 27.13 Slider & Range Inputs

#### Range 4 Variants (`range-4-variants`)
```json
{
  "type": "range-4-variants",
  "variant1": "Don't agree",
  "variant2": "Agree a little less",
  "variant3": "Agree a little more",
  "variant4": "Agree most",
  "textLeft": "Reach a lower weight",
  "textRight": "Change my lifestyle to a healthier one",
  "variantColorBackground": "var(--button-background)",
  "variantColorText": "var(--light-background)"
}
```

#### Range Slider with Images (`range-slider`)
```json
{
  "type": "range-slider",
  "title": "Body fat range:",
  "start_option": 4,
  "options": [
    { "content": "5-9%", "image": "/img/quiz/range/r1.webp" },
    { "content": "10-14%", "image": "/img/quiz/range/r2.webp" }
  ]
}
```

#### Text Range Slider (`text-range-slider`)
```json
{
  "type": "text-range-slider",
  "title": "Text range slider",
  "name": "text-range",
  "start_option": 4,
  "start_content": 1,
  "end_content": 7,
  "options": [
    { "content": "1 day a week" },
    { "content": "2 days a week" }
  ]
}
```

### 27.14 Utility Blocks

#### Lottie Animation (`lottie`)
```json
{
  "type": "lottie",
  "src": "/projects/templates/lottie-sample.json",
  "options": { "loop": true, "autoplay": true }
}
```

#### Background Draggable (`background-draggable`)
```json
{
  "type": "background-draggable",
  "content": {
    "before_image": "/img/bg-draggable-p.png",
    "after_image": "/img/bg-draggable.webp"
  }
}
```

#### Answer Hint / Typing Hint (`answer-hint`)
```json
{
  "type": "answer-hint",
  "content": "<b>\"No\" to traditional labels or roles.</b><br>We'll help you...",
  "class": "type-effect"
}
```
`class: "type-effect"` enables typewriter animation.

#### File Upload (`file-upload`)
```json
{
  "type": "file-upload",
  "url": "/api/upload",
  "callback": "function(response) { console.log('File uploaded:', response.url, response.file); }",
  "label": "Upload file",
  "accept_types": "image/*",
  "required": false
}
```

#### Redirect URL (`redirect-url`)
```json
{
  "type": "redirect-url",
  "url": "/some-page",
  "delay": 0
}
```

#### Download App Banners (`download-app-banners`)
```json
{
  "type": "download-app-banners",
  "qr_code_text": "Scan QR code with your phone to install the app",
  "download_app_mode": "",
  "img_appstore": "/img/after-pay/app_store.svg",
  "img_googleplay": "/img/after-pay/google_play.svg",
  "appstore_link": "",
  "google_play_link": "",
  "web_link": ""
}
```
`download_app_mode`: `""` (adaptive - shows per platform) | `"show_all"`.

#### Slider: Image+Title+Text (`slider-results`)
```json
{
  "type": "slider-results",
  "hide_header": "true",
  "delay": 3000,
  "content": [
    { "image": "/img/creating/01.png", "title": "Jane Doe", "text": "" },
    { "image": "/img/creating/02.png", "title": "Jane Doe", "text": "" }
  ]
}
```

### 27.15 Payment Failed Actions Pattern

Used by `stripe-form`, `express-checkout`, `stripe-payment-request-button`, `payment-accordion`:

```json
{
  "payment_failed_actions": [
    {
      "error_code": ["card_error", "insufficient_funds", "expired_card"],
      "action": "open_popup",
      "popup_id": "popup_retry",
      "js_callback": ""
    }
  ]
}
```

**Error codes** (42 Stripe decline codes): `card_error`, `authentication_required`, `insufficient_funds`, `expired_card`, `fraudulent`, `generic_decline`, `incorrect_cvc`, `incorrect_number`, `lost_card`, `stolen_card`, etc. `action`: `"open_popup"` | `"js_callback"`.

### 27.16 Timer End Action Pattern

Used by `block-back-time-counter`, `timer-sticky`, `sale-timer`:

```json
{
  "on_timer_end_action": "open_popup",
  "on_timer_end_popup_id": "popup_expired",
  "on_timer_end_js_callback": "console.log('Timer ended')",
  "on_timer_end_redirect_url": "/paywall/another?user_id={user_id}"
}
```
`on_timer_end_action`: `""` (none) | `"open_popup"` | `"js_callback"` | `"redirect"`. Only the matching field is used.

### 27.17 Complete Block Type → Category Mapping (92 types)

| JSON Type | Editor Category | UI Title |
|-----------|----------------|----------|
| `answer-hint` | Content | Typing hint |
| `auto-swiper` | Loaders | Slider: Image+Text |
| `auto-swiper-reviews` | Loaders | Slider: User reviews |
| `background-draggable` | Content | Background Draggable |
| `before-after-animated` | Paywall | Before&After with Arrow |
| `block-back-time-counter` | Paywall | Timer |
| `button` | Content | Button Next |
| `button-after-pay` | Paywall | Button to After pay |
| `button-inline` | Paywall | Button - Normal |
| `button-link` | Content | Button with Link |
| `cancel-subscription-button` | Structures | User Subscription Cancel Button |
| `checkout-summary` | Paywall | Checkout summary |
| `city` | Questions | Geo Location Select |
| `columns` | Structures | Columns with blocks |
| `container` | Structures | Container |
| `country` | Questions | Country |
| `customers-joined` | Structures | Customers joined |
| `date` | Questions | Date field |
| `date-format` | Questions | Date 3 Dropdowns |
| `download-app-banners` | Structures | Download App Banners |
| `email` | Questions | Email field |
| `express-checkout` | Paywall | Stripe Wallets Express |
| `faq-question` | Structures | FAQ question |
| `file-upload` | Questions | File Upload |
| `graph` | Content | Graph |
| `graph-new` | Content | Graph 2 - Beta |
| `height` | Questions | Height |
| `html` | Content | HTML |
| `hubx-form` | Paywall | Hubx Form |
| `image` | Content | Image |
| `js-script` | Content | JS Code |
| `liking` | Questions | Tinder Like |
| `list` | Content | List |
| `lottie` | Structures | Lottie Animation |
| `number` | Questions | Number field |
| `one-click-pay-button` | Paywall | Button Upsell 1 click |
| `options` | Questions | Single choice |
| `options-evaluation` | Questions | Rate 1-5 |
| `options-image-horizontal` | Questions | Single choice Images Horizontal |
| `options-images` | Questions | Single choice Images+Label |
| `options-images-small` | Questions | Single choice Images small |
| `options-multiple` | Questions | Multiple choice |
| `options-multiple-images` | Questions | Multiple choice Images |
| `paddle-form` | Paywall | Paddle Form |
| `paragraph` | Content | Paragraph |
| `password` | Questions | Password field |
| `pay-button` | Paywall | Button to Pay |
| `payment-accordion` | Paywall | Payment Method Selector |
| `payment-terms` | Paywall | Payment Terms |
| `paypal-button` | Paywall | PayPal button |
| `paywall-selector` | Structures | Trial price selector |
| `personalization-block` | Paywall | Selected Goals |
| `popup-email` | Questions | Email popup |
| `powered-stripe` | Paywall | Powered by Stripe |
| `prices-list` | Paywall | Prices list |
| `primer-form` | Paywall | Primer Form |
| `progress-bars` | Loaders | Progress bars |
| `progress-bar-cards` | Loaders | Progress bars cards |
| `progress-circle` | Loaders | Progress Circle |
| `range-4-variants` | Questions | Range 4 variants |
| `range-slider` | Questions | Range slider |
| `redirect-url` | Structures | Redirect to URL |
| `required-checkbox` | Questions | Checkbox |
| `review` | Structures | Review: Card with stars |
| `review-card` | Structures | Review: Expert card |
| `review-fb` | Structures | Review: Facebook |
| `safe-checkout-banners` | Paywall | Payments system banners |
| `sale-timer` | Paywall | Timer with Promocode |
| `scratch-discount` | Questions | Interactive: Scratch Discount |
| `send-download-link` | Structures | Download App Email Btn |
| `signature` | Questions | Interactive: Signature |
| `slider-results` | Structures | Slider: Image+Title+Text |
| `solidgate-form` | Paywall | Solidgate Checkout Form |
| `sort-select` | Questions | Select with sorting |
| `spin-wheel` | Questions | Interactive: Spin the Wheel |
| `spinner` | Loaders | Spinner |
| `stripe-address-element` | Paywall | Stripe Address Element |
| `stripe-embedded-form` | Paywall | Stripe Embedded Form |
| `stripe-form` | Paywall | Stripe Checkout Form |
| `stripe-payment-request-button` | Paywall | Stripe Payment Request |
| `sub-title` | Content | Sub-title |
| `sub-title-gray` | Content | Sub title gray |
| `subscriptions-list` | Structures | User Subscription List |
| `text` | Questions | Text field |
| `text-range-slider` | Questions | Text range slider |
| `time-format` | Questions | Time 3 Dropdowns |
| `time-input` | Questions | Time field |
| `timer-sticky` | Paywall | Timer sticked to top |
| `title` | Content | Title |
| `toggle` | Structures | Toggle |
| `tos-check` | Paywall | Terms checkbox |
| `translations` | Questions | Translations switcher |
| `twitter-review` | Structures | Review: Twitter |
| `update-subscription-button` | Structures | Button Update Subscription |
| `video` | Content | Video |
| `weight` | Questions | Weight |

---

*Document generated: 2025-02-05*
*Updated: 2025-02-05 - Added EJS template system, CSS theming, complete block type catalog*
*Updated: 2026-02-07 - Added backend API endpoints, admin panel architecture, authentication, project config, plans/prices schemas, webhook system, downsell onclose admin UI configuration, paywall editor screen architecture, complete block type catalog (70+ types with editor UI name mapping), quiz editor screen architecture with screen properties, quiz-specific block schemas, window.quiz top-level structure, expanded block schemas from demo quiz, css_variables pattern, screen-level JSON properties, editor styling themes, custom_json usage, subscription management, analytics dashboard (8 API functions), quiz creation form (all fields, 41 languages, ~800+ CSS variables theming system)*
*Updated: 2026-02-07 - Complete block JSON schemas (92 block types) extracted from admin editor: availableBlockProperties, blocksPropertiesConfig, and default JSON from addBlock(). Full payment form schemas (Stripe/Paddle/PayPal/etc), interactive blocks (scratch/spin/signature), graph configs, timer patterns, container nesting, subscription management buttons.*
*Based on analysis of: app.bundle.js (v0.0.2874), app.js, payment-page.js, screen-content-template.ejs, block-templates.ejs (v0.0.2877), style.min.css, theme-*.css*
*Backend data extracted from: app.web2wave.com admin panel (Chrome DevTools MCP), go.photoshield.ai client-side globals, go.whoiswho.ai client-side globals*
*Verified across: glam.web2wave.com, quiz.momslab.app, go.photoshield.ai, go.whoiswho.ai*
