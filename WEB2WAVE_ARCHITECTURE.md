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

Web2wave supports 60+ content block types, organized by category:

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
| `lottie` | Lottie animation | `src`, `options` |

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

#### Buttons & Actions

| Type | Description | Key Properties |
|------|-------------|----------------|
| `button` | Quiz navigation button | `content`, `data-screen-next` |
| `button-link` | External link button | `url`, `content` |
| `button-after-pay` | Post-purchase button | `url` |
| `button-inline` | Inline action button | `content`, `icon` |
| `pay-button` | Payment trigger button | `pay_button_onclick`, `content` |
| `one-click-pay-button` | One-click purchase | `price_id`, `success_message` |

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
| `prices-list` | Subscription plan cards | `prices_override[]`, `pay_button_onclick` |
| `checkout-summary` | Order summary | `content` |
| `safe-checkout-banners` | Trust badges (Visa, MC, etc.) | - |
| `powered-stripe` | "Powered by Stripe" badge | - |
| `tos-check` | Terms checkbox | `content` |
| `payment-terms` | Payment terms text | `content` |
| `timer-sticky` | Sticky countdown + CTA | `time`, `content`, `Button text` |
| `sale-timer` | Sale countdown display | `time`, `sale`, `sale_old` |
| `paywall-selector` | Trial/No-trial toggle | `options[]`, `selected_index` |
| `subscriptions-list` | User's active subscriptions | - |

#### Progress & Loading

| Type | Description | Key Properties |
|------|-------------|----------------|
| `spinner` | Loading spinner | - |
| `progress-circle` | Circular progress | `time`, `percent`, `on_progress_end` |
| `progress-bars` | Multiple progress bars | `options[]`, `duration`, `progress_complete_content` |
| `progress-bar-cards` | Progress cards slider | `options[]`, `Delay in Miliseconds` |

#### Reviews & Social Proof

| Type | Description | Key Properties |
|------|-------------|----------------|
| `review` | Star rating review | `title`, `content`, `name`, `star_rating` |
| `review-fb` | Facebook-style review | `name`, `image`, `date`, `comment` |
| `review-card` | Expert/testimonial card | `name`, `image`, `content` |
| `auto-swiper` | Auto-scrolling slider | `options[]`, `Delay in Miliseconds` |
| `auto-swiper-reviews` | Reviews carousel | `options[]` |
| `slider-results` | Before/after slider | `content[]`, `hide_header` |
| `customers-joined` | Customer count ticker | `title`, `customers[]` |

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
| `download-app-banners` | App store badges | `app_store_link`, `google_play_link` |
| `send-download-link` | Email download link button | `content` |
| `redirect-url` | Page redirect | `url`, `delay` |
| `answer-hint` | Contextual hint | `content` |
| `block-back-time-counter` | Block back navigation timer | `time` |
| `sort-select` | Sortable select dropdown | - |
| `graph-linear` | Linear graph display | `options[]`, `axis_y_color` |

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

### Configuration Requirements

To enable downsell, set in `window.popups[0]` (checkout popup):
```javascript
{
  id: "popup_2",
  onclose: "popup_3",        // ← Must match downsell popup ID
  onclose_url: "popup_3",    // ← Same value
  content: [...]
}
```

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

*Document generated: 2025-02-05*
*Updated: 2025-02-05 - Added EJS template system, CSS theming, complete block type catalog*
*Based on analysis of: app.bundle.js (v0.0.2874), app.js, payment-page.js, screen-content-template.ejs, style.min.css, theme-*.css*
*Verified across: glam.web2wave.com, quiz.momslab.app, go.photoshield.ai*
