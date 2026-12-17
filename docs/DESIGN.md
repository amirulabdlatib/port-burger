# Port Burger design

Final version, 17 December 2026. Matches the Doop canvas "Port Burger", design A "Mustard Stack".

Food ordering demo for delivery or pickup. Next.js, Tailwind CSS v4, phone first, light theme only.

**If two things disagree:** Doop decides how it looks. This file and `SCOPE.md` decide the words, prices and how it works. Section 12 lists what not to copy from Doop.

## 1. Direction

**Idea: smashed flat, stacked high.** Titles are wide and heavy, like a patty pressed on the grill. Photos sit in a bun shape: very round on top, almost flat at the bottom.

| Principle | What it means |
|---|---|
| One loud area | The mustard hero is the only big block of bright colour. Everything below it is calm |
| Food first | Photos are the decoration. No patterns or stickers around them |
| One main action | Each screen has one filled main button |
| Price always visible | The customer never has to open something to see what it costs |
| Thumb friendly | On phones, the cart, options and checkout buttons stay at the bottom of the screen |

## 2. Tokens

Paste this into `globals.css` after `@import "tailwindcss";`.

```css
@theme {
  /* Colour */
  --color-brand: #1b5e3b;
  --color-brand-dark: #144a2e;
  --color-ink: #0f2e1e;
  --color-muted: #4a6355;
  --color-accent: #ffc527;
  --color-accent-soft: #fff1c2;
  --color-surface: #ffffff;
  --color-tint: #ecf4ea;
  --color-line: #cfe0d2;
  --color-field: #7f9587;
  --color-alert: #c7321b;
  --color-alert-soft: #fdece8;

  /* Type */
  --font-sans: "Archivo Variable", "Archivo", system-ui, sans-serif;
  --text-display-lg: 4rem;
  --text-display: 2.25rem;
  --text-title-lg: 1.75rem;
  --text-title: 1.5rem;
  --text-heading: 1.125rem;
  --text-body: 1rem;
  --text-small: 0.875rem;
  --leading-display: 1;
  --leading-heading: 1.3;
  --leading-body: 1.5;
  --tracking-display: -0.02em;
  --font-weight-regular: 400;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;
  --font-weight-black: 900;

  /* Spacing, 4px base. Same values as Tailwind's p-1, p-2 and so on. */
  --spacing-1: 0.25rem;
  --spacing-2: 0.5rem;
  --spacing-3: 0.75rem;
  --spacing-4: 1rem;
  --spacing-6: 1.5rem;
  --spacing-8: 2rem;
  --spacing-12: 3rem;
  --spacing-16: 4rem;
  --spacing-24: 6rem;

  /* Shape */
  --radius-base: 0.5rem;
  --radius-panel: 1rem;
  --radius-bun: 1.75rem;
  --radius-pill: 999px;

  /* Layout */
  --container-page: 75rem;
  --container-form: 35rem;
  --breakpoint-sm: 40rem;
  --breakpoint-lg: 64rem;

  /* Depth and motion */
  --shadow-float: 0 8px 24px rgb(15 46 30 / 0.24);
  --ease-out-soft: cubic-bezier(0.2, 0.8, 0.2, 1);
}

:root {
  --duration-quick: 120ms;
  --duration-panel: 240ms;
}
```

## 3. Colour

| Token | Hex | Use for |
|---|---|---|
| `brand` | `#1B5E3B` | Main buttons, plus buttons, selected state, combo panels, progress steps |
| `brand-dark` | `#144A2E` | Main button hover and pressed |
| `ink` | `#0F2E1E` | Text, phone cart bar |
| `muted` | `#4A6355` | Descriptions, helper text |
| `accent` | `#FFC527` | Hero background only |
| `accent-soft` | `#FFF1C2` | Popular label |
| `surface` | `#FFFFFF` | Page and panel background |
| `tint` | `#ECF4EA` | Selected option row, place box, missing photo |
| `line` | `#CFE0D2` | Dividers, order summary border on desktop |
| `field` | `#7F9587` | Input, checkbox, radio and second button borders, on white only |
| `alert` | `#C7321B` | Errors and "Remove" |
| `alert-soft` | `#FDECE8` | Error background, if one is needed |

| Pair | Contrast | Result |
|---|---|---|
| `ink` on `surface` | 14.69 | Pass |
| `ink` on `accent` | 9.28 | Pass |
| `muted` on `surface` | 6.55 | Pass |
| `muted` on `tint` | 5.83 | Pass |
| White on `brand` | 7.75 | Pass |
| `alert` on `surface` | 5.38 | Pass |
| `field` on `surface` | 3.21 | Pass for borders, never for text |
| `muted` on `accent` | 4.14 | **Fail.** Use `ink` on mustard |
| `accent` on `surface` | 1.58 | **Fail.** No mustard text or icons on white |

## 4. Typography

One typeface, **Archivo**, at two widths. Use the npm package `@fontsource-variable/archivo` and import the version with the width axis, otherwise titles will not look wide.

```css
@import "@fontsource-variable/archivo/wdth.css";

.smashed {
  font-stretch: 125%;
  font-weight: 900;
  line-height: 1;
  letter-spacing: -0.02em;
}
```

| Style | Phone | Desktop | Weight | Width | Use for |
|---|---|---|---|---|---|
| Display | 36 | 64 | 900 | 125% | Hero headline only |
| Title | 24 | 28 | 900 | 125% | Logo, page and section titles, combo names |
| Heading | 18 | 18 | 700 | 100% | Item names, form section names |
| Body | 16 | 16 | 400 | 100% | Text, inputs |
| Label | 16 | 16 | 600 | 100% | Buttons, tabs, field labels |
| Price | 16 | 18 | 700 | 100% | Prices, totals |
| Small | 14 | 14 | 400 | 100% | Descriptions, helper text. Nothing goes smaller |

- Sentence case everywhere. No all caps
- Prices use `tabular-nums` and always two decimals: `RM14.90`
- Text is left aligned. Amounts are right aligned

## 5. Spacing and layout

| px | Typical use |
|---|---|
| 4 | Name to description |
| 8 | Label to input |
| 12 | Inside option rows |
| 16 | Phone page margin, photo to text |
| 24 | Between menu items, panel padding |
| 32 | Desktop page margin, section padding on phone |
| 48 | Between sections on phone |
| 64 | Between sections on desktop |
| 96 | Desktop hero top and bottom |

| | Phone, under 640 | Tablet, 640 to 1023 | Desktop, 1024 and up |
|---|---|---|---|
| Hero | Text, then photo under it | Text, then photo under it | Text left, photo right |
| Burgers | Rows, photo left | 2 columns | 3 columns, photo on top |
| Combos | Stacked, photo on top | 2 columns | 2 columns, photo left |
| Sides and drinks | One after the other | Side by side | Side by side |
| Cart | Bottom bar opens a sheet | Bottom bar opens a sheet | Header button opens a right drawer |
| Checkout | One column, button fixed at the bottom | One column | Form left, at most 560. Order summary right, sticky |
| Order status | One column | One column | Progress left, order summary right |

Widest page is 1200.

## 6. Shape and depth

| Shape | Value | Use for |
|---|---|---|
| Bun | `28px 28px 8px 8px` | Food photos |
| `radius-base` | 8 | Inputs, option rows, place box |
| `radius-panel` | 16 | Combo panels, dialogs, order summary, top corners of sheets |
| `radius-pill` | 999 | Buttons, toggle, labels, cart bar |

- Only the cart bar, sheets, dialog and drawer have the shadow
- Menu items have no border, box or shadow
- Behind a sheet, dialog or drawer, dim the page with `ink` at 50%

## 7. Components

| Component | Spec |
|---|---|
| **Logo** | Burger icon and "Port Burger" in title style |
| **Main button** | 48 high pill, `brand`, white label. Full width on phones |
| **Second button** | 48 high pill, white, 1px `field` border, `ink` label |
| **Plus button** | 44 round, `brand`, white plus. On burgers, sides and drinks |
| **Combo add button** | White pill, "Add" in `ink` |
| **Text button** | Underlined. "Back to menu" has a back arrow icon. "Remove" is `alert` |
| **Category tabs** | 52 high, sticky. Selected tab has `ink` text and a 3px `brand` underline |
| **Burger item, phone** | 132 square photo left. Name, description, then price and plus button |
| **Burger item, desktop** | 4:3 photo on top. Name, description, then price and plus button |
| **Side or drink row** | 80 square photo, name and description. Price above the plus button on the right |
| **Combo panel** | `brand` background, white text, 16 padding. Photo, name, contents, price, saving, add button |
| **Popular label** | `accent-soft` pill, `ink` text, beside the item name |
| **Cart bar, phone** | 56 high `ink` pill, 16 from the bottom. Item count in a `brand` circle, "View order", total on the right |
| **Cart button, desktop** | `brand` pill in the header: "Your order, RM33.30" |
| **Option row** | At least 48 high. Radio or checkbox left, extra price right. Selected row is `tint` |
| **Quantity stepper** | Round 44 minus and plus buttons, number between |
| **Cart line** | 64 photo, name, choices under it, price right, stepper, "Remove" |
| **Delivery / pickup toggle** | 56 high white pill with a `line` border. Selected half is `brand`, white text. At checkout only |
| **Input** | 48 high, 1px `field` border, radius 8, label above, 16 text |
| **Area row** | Option row with the area name in bold, address under it in `muted`, fee on the right |
| **Time choice** | Option row with a radio, same as the pickup time rows in Doop |
| **Place box** | `tint` box with a location pin, name and address |
| **Progress steps** | 4 steps down the page, joined by a line. Done: `brand` circle with a tick. Current: `brand` ring with a dot, bold text and "Now". Next: `field` outline, `muted` text |
| **Order summary** | Quantity, name, choices, price. Then subtotal, delivery fee, total. White panel with a `line` border on desktop |

Icons come from Material Symbols, the same set Doop uses.

### States

| State | Treatment |
|---|---|
| Focus | 3px `ink` outline, 2px gap. White on `brand` or `ink` |
| Pressed | Scale to 0.98 |
| Error | `alert` border, an error icon and a message under the field |
| Empty | One sentence and one button |
| Photo missing | `tint` block in the same shape, with the item name |

### Motion

| Moment | Motion |
|---|---|
| Sheet, dialog or drawer opens | Slides in, 240ms, `ease-out-soft` |
| Button press, toggle | 120ms |
| Item added | Cart count and total update, with one small bump |

No scroll animations. Turn movement off when the device asks for reduced motion.

## 8. Screens

| Screen | Doop frames |
|---|---|
| Menu | Menu phone, Menu desktop |
| Item options | Item options phone, Item options phone full, Item options desktop |
| Cart | Cart phone, Cart desktop, Cart empty phone |
| Checkout | Checkout delivery phone, Checkout pickup phone, Checkout errors phone, Checkout desktop |
| Order status | Order received phone, Order on the way phone, Order ready pickup phone, Order status desktop |

### Menu

1. **Header:** logo. On desktop, the cart button on the right
2. **Hero, mustard:** no toggle and no address
   - Small line: "Klang, open daily till 11pm"
   - Headline: "Smashed flat, stacked high."
   - Text: "Beef pressed thin on a 230°C grill until the edges go crisp."
   - Photo: Double Dock, 4:3, bun shape. Full width under the text on phones
3. **Tabs:** Burgers, Combos, Sides, Drinks
4. **Menu:** the 12 items in section 9
5. **Footer:** logo, "Lot 12, Jalan Contoh, 41000 Klang", "Open daily 11am to 11pm", and the demo line from `SCOPE.md`
6. **Cart bar:** phones and tablets only, hidden while the cart is empty

### Item options

- Phone: sheet, 90% of the screen height. Desktop: 880 wide dialog, photo and name left, options right
- Order: photo, name, price, description, Patty, Sauce, Add extra, Leave out, Make it a meal
- "Choose 1" or "Choose any" sits on the right of each group name
- Fixed at the bottom: quantity, and "Add to cart, RM29.90" with the live price

### Cart

- Title "Your cart", close button, cart lines
- Fixed at the bottom: subtotal, "Delivery fee is added at checkout.", and "Go to checkout"
- Empty: "Your cart is empty. Pick a burger to start." and "See the menu"

### Checkout

| Part | Delivery | Pickup |
|---|---|---|
| Top | "Back to menu", "Checkout", toggle | Same |
| Your details | Name, phone | Same |
| Where | "Where do you want to collect?" with 4 area rows | "Pick up from" with the place box |
| When | "What time?" with the times for that area | "Pickup time": "As soon as possible, about 20 minutes" or "Choose a time" |
| Notes | "Notes", optional | Same |
| Payment | "Cash at the collection point" or "DuitNow transfer" | "Cash at the counter" or "DuitNow transfer" |
| Your order | Items, subtotal, delivery fee, total | Items, subtotal, total |
| Button | "Place order, RM48.30" | "Place order, RM44.30" |

- Under DuitNow, when it is selected: "We send the DuitNow details on WhatsApp after you order."
- The customer never types an address
- Changing the area updates the times, fee and total straight away

| Error | Message |
|---|---|
| No name | "Enter your name." |
| No phone, or a wrong one | "Enter a phone number, like 012-345 6789." |
| No area | "Choose an area." |
| No time | "Choose a time." |
| Delivery under RM20.00 | "Delivery starts from RM20.00. Add RM5.10 more, or switch to pickup." Show the real amount |

### Order status

From top to bottom: logo, title, order line, progress steps, "Send order on WhatsApp", "This opens WhatsApp with your order filled in.", place and time, your order, payment, "Order something else".

| Step | Delivery | Pickup |
|---|---|---|
| 1 | Received: "We got your order, Aisyah" | Received: "We got your order, Aisyah" |
| 2 | Preparing: "We're making your order" | Preparing: "We're making your order" |
| 3 | On the way: "Your order is on the way" | Ready to collect: "Your order is ready" |
| 4 | Arrived: "Your order has arrived" | Collected: "Order collected" |

| | Delivery | Pickup |
|---|---|---|
| Order line | "Order PB1047. Collect it today at 6:30 PM." | "Order PB1048. Collect it at the counter." |
| Place label | "Collect at" | "Pick up from" |

## 9. Menu

12 items in 4 categories, in this order. All photos come from the "Images" page in Doop.

### Burgers

"Smashed to order."

| Item | Description | Price | Photo | Pexels ID |
|---|---|---|---|---|
| The Port Classic (Popular) | Single smashed beef patty, cheddar, pickles, onion, Port sauce. | RM14.90 | `port-classic.jpg` | 20722035 |
| Double Dock (Popular) | Two smashed patties, double cheddar, caramelised onion. | RM19.90 | `double-dock.jpg` | 20722044 |
| Harbour Bacon | Smashed beef, beef bacon, cheddar, lettuce, smoky mayo. | RM18.50 | `harbour-bacon.jpg` | 20722030 |
| Crispy Gull | Buttermilk fried chicken thigh, slaw, sriracha mayo. | RM16.90 | `crispy-gull.jpg` | 20722058 |
| Green Light | Smashed beef, avocado, cheddar, tomato, lime mayo. | RM17.90 | `green-light.jpg` | 20722029 |
| Smokestack | Smashed beef, smoked cheddar, mushrooms, BBQ glaze. | RM18.90 | `smokestack.jpg` | 23910856 |

### Combos

"Burger, fries and a drink for less."

| Item | What's in it | Price | Saving | Photo | Pexels ID |
|---|---|---|---|---|---|
| Captain's Combo | Double Dock, shoestring fries and a calamansi lemonade | RM27.90 | Save RM5.40 | `captains-combo.jpg` | 38896826 |
| Deckhand Duo | Two Port Classics, two fries and two lemonades | RM48.90 | Save RM7.70 | `deckhand-duo.jpg` | 10831651 |

### Sides

"Fried fresh, salted right away."

| Item | Description | Price | Photo | Pexels ID |
|---|---|---|---|---|
| Shoestring Fries | Skin-on, sea salt, Port sauce on the side. | RM6.90 | `shoestring-fries.jpg` | 27758755 |
| Onion Rings | Thick-cut, crisp batter, garlic dip. | RM7.90 | `onion-rings.jpg` | 29392059 |

### Drinks

"Made in-house every morning."

| Item | Description | Price | Photo |
|---|---|---|---|
| Calamansi Lemonade | Fresh calamansi, mint, crushed ice. | RM6.50 | `calamansi-lemonade.jpg` |
| Cookies & Cream Shake | Vanilla soft serve, crushed cookies. | RM11.90 | `cookies-cream-shake.jpg` |

If a price changes, work out the combo savings again.

## 10. Photos

| Place | Shape |
|---|---|
| Hero | 4:3, uses `double-dock.jpg` |
| Burger | 1:1 on phone, 4:3 on desktop |
| Combo | About 16:10 on phone, almost square on desktop |
| Side and drink | 80 square |
| Item options | 4:3 on phone, 1:1 on desktop |
| Cart line | 64 square |

- Export each frame from Doop as JPG, 940 × 650, into `public/images/`. Don't load them from doop.design
- Use `object-fit: cover`, with the food in the middle
- Alt text is the item name

## 11. Words

| Say | Don't say |
|---|---|
| Add to cart, RM14.90 | Submit |
| Place order | Confirm transaction |
| Enter a phone number, like 012-345 6789 | Invalid input |
| Your cart is empty. Pick a burger to start. | Oops! Nothing here |

No exclamation marks and no emoji.

## 12. Don't copy these from Doop

The canvas still showed these on 17 December 2026. Build the right side.

| In Doop | Build this |
|---|---|
| Classic Smash RM12.90 in options, cart, checkout and order status | The Port Classic RM14.90 |
| Cheesy Wedges RM9.90, Iced Lemon Tea RM4.90 | Onion Rings RM7.90, Calamansi Lemonade RM6.50 |
| House sauce | Port sauce |
| Three meal options at +RM6.00 | One: "Fries and calamansi lemonade" +RM8.00 |
| Totals RM25.90, RM40.70, RM44.70 | RM29.90, RM44.30, RM48.30 |
| Area dropdown, address field, notes for the rider | 4 area rows, time choices, optional notes |
| "Cash to the rider" | "Cash at the collection point" |
| "Delivery to 18, Jalan Contoh 3" and "about 45 minutes" | "Collect at" with the collection point and time |
| Last delivery step "Delivered" | "Arrived" |
| "Halal" in the hero and burger section | Leave it out |
| "Delivered in about 30 minutes, or ready to collect in 15" | Leave it out |
| "Port Klang" above the headline | "Klang" |
| Search button on phone, "Sign in" on desktop | Leave both out |
| Footer address 12 Jalan Pelabuhan and a phone number | Lot 12, Jalan Contoh, 41000 Klang, and no phone number |
| Photo placeholders in options and cart | The real menu photos |

## 13. Check before calling a screen done

- [ ] Looks like its Doop frame, apart from section 12
- [ ] Works at 360, 390, 768 and 1440 wide with no sideways scroll
- [ ] Touch targets are at least 44 × 44
- [ ] Text uses only the colour pairs that pass in section 3
- [ ] Totals add up
- [ ] Empty, error and photo missing states exist
- [ ] Only tokens are used, no stray colours or sizes
