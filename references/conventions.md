# Convention Catalog

The patterns users expect, organized by surface. Each entry states **the convention**, **why
users expect it** (the mental model it comes from), and **the common violation** to watch for.
Treat each convention as the *default* in design and the *baseline* in review. Deviation requires
justification (see `review-rubric.md`).

These are conventions for mainstream Western web/app audiences as of the mid-2020s. They evolve,
and they flip in right-to-left locales (mirror left/right placements for Arabic, Hebrew, etc.).

---

## 1. Global layout & chrome

| Element | Convention | Why / mental model | Common violation |
|---|---|---|---|
| Logo | Top-left, and it links to the homepage | Every site does this; the logo is the universal "home" button | Logo not clickable, or centered with no home link |
| Primary nav | Horizontal bar across the top (desktop) | Scanned first; matches near every site | Nav hidden in a hamburger on desktop with room to spare |
| Account / profile | Top-right corner | Gmail, Amazon, banking apps all put it there | Profile buried in a footer or left rail |
| Search | Top, often center or near top-right, with a magnifying-glass icon | Universal placement | Search hidden behind an unlabeled icon, or absent on a content-heavy site |
| Cart | Top-right, cart/bag icon, with an item-count badge | Amazon-established standard | Cart mid-page or with no running count |
| Footer | Bottom, holds secondary links: About, Contact, Legal, Privacy, social | Users scroll to the bottom expecting exactly this | Critical links *only* in the footer; missing legal/contact |
| Page width | Constrained, centered content column on large screens | Reading comfort; matches the web | Full-bleed text lines spanning 2000px |

**Reading pattern:** Western users scan in an **F-pattern** (top, then down the left). Put the most
important things top and left. The top-left-to-bottom-right diagonal carries the most attention.

---

## 2. Navigation

- **Standard labels.** "Home", "Products"/"Shop", "Pricing", "About", "Contact", "Blog". Clever
  renames ("The Lab", "Our Universe") raise the cost of finding things — users translate before
  they click.
- **Current location is indicated.** The active nav item is visibly highlighted; breadcrumbs show
  depth on deep sites. Users must always be able to answer "where am I?"
- **Logo = home.** Covered above, but it is the single most-relied-on navigation affordance.
- **Hamburger menu (☰)** means "menu hidden here" — acceptable and expected on **mobile**. On
  **desktop** it hides navigation that users expect to see, lowering discoverability; use it only
  for genuinely secondary items.
- **Back button must work.** The browser/OS back button is sacred. Never break it, hijack it, or
  trap the user. In-app, a back affordance goes top-left.
- **Sticky headers** that keep nav reachable on long pages are now expected, not novel.
- **Footer mirrors / extends nav** for secondary destinations.

---

## 3. Links, buttons & affordances

- **Links look clickable.** Underlined and/or a distinct color; the pointer cursor on hover. Don't
  underline non-links or color body text like links — both train mistrust.
- **Buttons look like buttons.** A filled or clearly bordered shape with a label. Flat text that's
  actually a button gets missed; a styled "button" that isn't clickable frustrates.
- **One primary action per view.** The primary action is the most visually prominent (filled,
  high-contrast). Secondary actions are quieter (outline/ghost). Don't make five buttons all shout.
- **Destructive actions are visually distinct** (often red) and confirmed before they execute.
- **Action labels say what happens** — "Save changes", "Add to cart", "Send", "Delete account" —
  not "OK"/"Submit"/"Click here". The label is a promise.
- **Target size.** Tap targets ≥ ~44×44px (Fitts's Law); don't crowd small targets. Important
  actions get larger, closer-to-thumb placement.

---

## 4. Forms & inputs

- **Labels are visible and persistent**, above or beside the field. Placeholder-only labels
  disappear on typing and fail accessibility — avoid them as the sole label.
- **Logical order & grouping.** Match the user's real-world sequence (name → email → password;
  shipping → billing → payment). Group related fields.
- **One column.** Single-column forms are scanned and completed faster than multi-column.
- **Right input for the data.** Date picker for dates, dropdown/segmented control for a small fixed
  set, radio buttons for one-of-few visible choices, checkboxes for multi-select, native
  `type="email"`/`tel`/`number` to trigger the right mobile keyboard.
- **Inline, specific validation.** Validate on blur/submit; show the error *at the field*, in plain
  language, saying how to fix it ("Password needs 8+ characters"), not "Invalid input".
- **Never clear the form on error.** Preserve everything the user typed.
- **Required vs optional is marked** consistently. Keep forms as short as the task truly requires —
  every field is friction.
- **Show password toggle**, autofill support, and `autocomplete` attributes are expected.
- **The primary submit button states the outcome** and sits at the end of the flow.

---

## 5. Authentication (login / sign-up)

- **"Log in" and "Sign up" are distinct and both reachable**, typically top-right.
- **Email + password** is the baseline; offer **social / SSO** buttons ("Continue with Google/Apple")
  above or beside it — users expect the option and recognize the branded buttons.
- **"Forgot password?"** link sits right by the password field. Its absence is a usability failure.
- **Show clear, specific errors** without leaking which field was wrong in a way that aids attackers
  ("Email or password is incorrect").
- **Don't force account creation** before users can explore value; offer guest checkout / "try first".
- **Respect password managers and autofill** (proper field names/types). Don't block paste.

---

## 6. Search

- **Magnifying-glass icon** = search, universally. A labeled field is even safer.
- **Top of page**, near center or right.
- **Autocomplete / suggestions** as users type are expected on content- or product-heavy sites.
- **Results show what was searched**, a result count, and **a helpful empty state** ("No results
  for X — try Y") rather than a blank page.
- **Forgiving search** — tolerate typos, synonyms, and case. Users expect Google-grade leniency.

---

## 7. E-commerce

- **Product card:** image, name, price, and rating, all visible; the whole card is clickable.
- **Product page:** gallery on the left/top, details (title, price, options, Add-to-cart) on the
  right/below, description and reviews further down. Add-to-cart is the prominent primary action.
- **Cart:** top-right bag/cart icon with a live item count; a cart page lets users edit quantities
  and see the subtotal before committing.
- **Checkout:** a **short, linear, stepped** flow (Cart → Shipping → Payment → Review → Confirm),
  with a **visible progress indicator**. Offer **guest checkout**. Show total cost — including
  shipping and tax — **before** asking for payment (surprise costs are the top cart-abandon cause).
- **Trust signals** near the buy button: security badges, return policy, accepted-payment logos.
- **Order confirmation** screen + email after purchase, with a clear summary and next steps.

---

## 8. Icons & their expected meanings

Use icons for their conventional meaning; never reassign a well-known icon. When an icon is even
slightly ambiguous, **add a text label**.

| Icon | Means | Don't use it for |
|---|---|---|
| 🔍 magnifying glass | Search | Zoom-only, unless clearly in an image viewer |
| 🏠 house | Home | Anything else |
| ☰ three lines | Menu | A list/sort control |
| 🛒 / 🛍 cart/bag | Shopping cart | Saved items |
| ❤️ heart | Favorite / save / like | Health, unless that's the domain |
| ⭐ star | Rating / favorite | (Pick one meaning and keep it consistent) |
| 👤 person | Account / profile | Generic "people" content |
| ⚙️ gear | Settings | Tools/build |
| 🗑 trash | Delete | Archive (use a box icon) |
| ✕ | Close / dismiss | Delete data |
| ＋ | Add / create | — |
| ⋮ / ⋯ | More actions (overflow menu) | — |
| ↩ / ← | Back / undo | — |
| 🔔 bell | Notifications | — |
| ⬇ down chevron | Expand / dropdown | — |

---

## 9. Feedback & system states

Users expect the system to always tell them what's happening (Nielsen heuristic #1: visibility of
system status).

- **Loading:** show a spinner/skeleton for waits; skeleton screens for content, progress bars for
  determinate tasks. Never leave a frozen-looking screen.
- **Success:** confirm completed actions ("Saved", toast/checkmark). Don't leave users guessing
  whether it worked.
- **Errors:** plain-language, specific, and recoverable — what went wrong and what to do next.
  Never show a raw stack trace or bare "Error 500" to end users.
- **Empty states:** explain why it's empty and what to do ("No projects yet — create your first").
  A blank screen reads as broken.
- **Confirmation for the irreversible:** deleting, paying, sending. But don't nag-confirm trivial,
  reversible actions — offer **Undo** instead.
- **Disabled states** look disabled and, ideally, hint why.

---

## 10. Mobile & touch

- **Bottom navigation bar** for primary destinations (3–5 items) on mobile apps — within thumb reach.
- **Hamburger / "More" tab** for secondary items.
- **Standard gestures:** swipe back, pull-to-refresh, tap to select, long-press for context.
  Don't override system gestures or invent obscure ones for core actions.
- **Thumb zone:** primary actions reachable at the bottom; avoid critical buttons top-center on tall
  phones.
- **Native-feeling controls:** use the platform's date pickers, selects, and sheets. iOS and Android
  users expect their own platform's idioms.
- **Tap targets ≥ 44×44px**, well-spaced.
- **No hover-only interactions** — there is no hover on touch; everything must work on tap.

---

## 11. Content, trust & accessibility (cross-cutting)

- **Scannable text:** clear headings, short paragraphs, bullets. Users scan, they don't read.
- **Descriptive link text** ("View pricing"), never "click here".
- **Visible contact & legal info** builds trust, especially for commerce and small business.
- **Sufficient color contrast** (WCAG AA: 4.5:1 body text) and **don't encode meaning in color
  alone** — pair it with text/icon (≈8% of men have color-vision deficiency).
- **Keyboard operable & focus-visible** — users expect Tab to move through interactive elements with
  a visible focus ring.
- **Respect platform/system defaults** for dark mode, reduced motion, and font scaling.

---

## How to read this catalog

These conventions encode where users *already* look and what they *already* expect. Following them
isn't unoriginal — it's the precondition for users noticing what's actually special about a product.
Match the convention by default; when tempted to break one, justify it with the framework in
`review-rubric.md`.
