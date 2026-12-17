# Port Burger scope

Final version, 17 December 2026. Design and menu are in `DESIGN.md`.

A small food ordering demo, used to win client projects. Port Burger is a made-up shop.

|                  |                                                             |
| ---------------- | ----------------------------------------------------------- |
| **Type**         | Frontend only, no backend                                   |
| **Stack**        | Next.js, TypeScript, Tailwind CSS v4                        |
| **Pages**        | 3                                                           |
| **Menu**         | 12 items                                                    |
| **Order types**  | Delivery to a collection point, or pickup at the restaurant |
| **Orders go to** | WhatsApp 601164134572                                       |
| **Main device**  | Phone first, also works on desktop                          |
| **Design**       | Doop canvas "Port Burger", design A "Mustard Stack"         |

## 1. Goal

A shop owner opens the link on their phone, places a test order in about a minute, and sees the full order ready to send in WhatsApp.

## 2. Pages

```
app/
├── page.tsx              # Menu, with item options and cart panels
├── checkout/page.tsx     # Delivery or pickup, details, time, payment, total
└── order/[id]/page.tsx   # Order status and WhatsApp button
```

| Page             | What the customer can do                                                                              |
| ---------------- | ----------------------------------------------------------------------------------------------------- |
| **Menu**         | Jump between 4 categories, open a burger, add items                                                   |
| ↳ Item options   | Change the burger, set the quantity, see the new price                                                |
| ↳ Cart           | Change quantities, remove items, go to checkout                                                       |
| **Checkout**     | Choose delivery or pickup, enter details, choose an area and time, choose how to pay, place the order |
| **Order status** | See progress, send the order on WhatsApp, start a new order                                           |

### Customer flow

```
Menu → options → cart → checkout (delivery or pickup) → order status → WhatsApp
```

## 3. In scope

### Menu

- 12 items: 6 burgers, 2 combos, 2 sides, 2 drinks
- The plus button opens the options for burgers. Combos, sides and drinks go straight into the cart
- The cart is still there after a page refresh

### Burger options

| Option         | Choices                                                                 | Applies to                                               |
| -------------- | ----------------------------------------------------------------------- | -------------------------------------------------------- |
| Patty          | Single, or double +RM5.00                                               | The Port Classic, Harbour Bacon, Green Light, Smokestack |
| Sauce          | Port sauce, spicy mayo, smoky BBQ                                       | All burgers. The burger's own sauce is selected first    |
| Extra          | Cheese +RM2.00, fried egg +RM2.00, beef bacon +RM4.00, jalapeno +RM1.50 | All burgers                                              |
| Leave out      | Onion, pickles                                                          | Burgers that have them                                   |
| Make it a meal | Fries and calamansi lemonade +RM8.00                                    | All burgers                                              |

### Delivery and pickup

The customer chooses this at checkout, not on the menu page. Delivery is selected first.

|               | Delivery                                                                                      | Pickup                                                   |
| ------------- | --------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| How it works  | The shop brings the order to a collection point. The customer collects it there at a set time | The customer collects it at the restaurant               |
| Where         | The collection point for the chosen area                                                      | Lot 12, Jalan Contoh, 41000 Klang                        |
| When          | A set time for that area                                                                      | As soon as possible (about 20 minutes), or a chosen time |
| Fee           | By area                                                                                       | Free                                                     |
| Minimum order | RM20.00, before the fee                                                                       | None                                                     |

**Collection points**

| Area         | Address                                            | Times, every day  | Fee    |
| ------------ | -------------------------------------------------- | ----------------- | ------ |
| Klang town   | Guard house, Jalan Contoh 3, 41000 Klang           | 12:30 PM, 6:30 PM | RM4.00 |
| Bukit Tinggi | Main gate, Taman Contoh, 41200 Klang               | 12:45 PM, 6:45 PM | RM5.00 |
| Port Klang   | Bus stop, Jalan Contoh Pelabuhan, 42000 Port Klang | 1:00 PM, 7:00 PM  | RM6.00 |
| Setia Alam   | Car park, Jalan Contoh Setia, 40170 Shah Alam      | 1:30 PM, 7:30 PM  | RM8.00 |

- If a delivery order is under RM20.00, checkout says how much more to add, or to switch to pickup
- All addresses are samples. Replace them for a real client
- Delivery orders close 45 minutes before each time
- A time that has closed today shows as tomorrow, for example "Tomorrow, 12:30 PM"
- The restaurant is open 11:00 AM to 11:00 PM. Pickup times are every 30 minutes, and the last one is 10:30 PM
- Outside these hours, pickup starts from 11:30 AM on the next open day

### Checkout

|          | Delivery                                 | Pickup                          |
| -------- | ---------------------------------------- | ------------------------------- |
| Required | Name, phone, area, time                  | Name, phone, time               |
| Optional | Notes                                    | Notes                           |
| Payment  | Cash at the collection point, or DuitNow | Cash at the counter, or DuitNow |

- The customer never types an address. The app shows the right one
- DuitNow is only a choice. No money moves in the demo
- Empty or wrong fields show a message that says how to fix them. The messages are in `DESIGN.md` section 8

### Order status

- Delivery: Received, Preparing, On the way, Arrived
- Pickup: Received, Preparing, Ready to collect, Collected
- The status moves by itself every few seconds, because there is no admin page
- The page always shows the address and time to collect

### WhatsApp message

The button opens a chat with **601164134572**, with the full order filled in. The customer still has to press send.

```
https://wa.me/601164134572?text=...
```

The message says delivery or pickup first, then the address that goes with it.

**Delivery**

```
*Port Burger order PB1047*
*DELIVERY*

Collect at: Guard house, Jalan Contoh 3, 41000 Klang
Area: Klang town
Time: Today, 6:30 PM

1 x The Port Classic  RM29.90
   - Double beef
   - Extra cheese
   - Meal: fries and calamansi lemonade
1 x Onion Rings  RM7.90
1 x Calamansi Lemonade  RM6.50

Subtotal: RM44.30
Delivery fee: RM4.00
*Total: RM48.30*
Payment: DuitNow

Name: Aisyah
Phone: 012-345 6789
```

**Pickup**

```
*Port Burger order PB1048*
*PICKUP*

Pick up at: Port Burger, Lot 12, Jalan Contoh, 41000 Klang
Time: As soon as possible, about 20 minutes

1 x The Port Classic  RM29.90
   - Double beef
   - Extra cheese
   - Meal: fries and calamansi lemonade
1 x Onion Rings  RM7.90
1 x Calamansi Lemonade  RM6.50

*Total: RM44.30*
Payment: Cash at the counter

Name: Aisyah
Phone: 012-345 6789
```

If the customer wrote notes, they go on the last line as "Notes: ...".

### Photos

- All 12 menu photos come from the "Images" page in Doop
- The hero uses the Double Dock photo
- Export each one from Doop as JPG and save it in `public/images/` with the file name in `DESIGN.md` section 9

## 4. Out of scope

| Not included                          | Can be a paid add-on |
| ------------------------------------- | -------------------- |
| Admin page or order board             | Yes                  |
| Database and API                      | Yes                  |
| Delivery to the customer's door       | Yes                  |
| Real payment (FPX, DuitNow QR, cards) | Yes                  |
| Login and customer accounts           | Yes                  |
| Menu search                           | Yes                  |
| Automatic WhatsApp messages           | Yes                  |
| Rider tracking and maps               | Yes                  |
| Vouchers and loyalty points           | Yes                  |
| Editing the menu without code         | Yes                  |
| Table booking                         | Yes                  |
| Bahasa Melayu version                 | Yes                  |
| Dark mode                             | No plan              |

If an idea is not in section 3, it goes on this list and not into the demo.

## 5. Data

| Data                                                                                            | Where it lives                       |
| ----------------------------------------------------------------------------------------------- | ------------------------------------ |
| Shop name, WhatsApp number, restaurant address, opening hours, collection points, fees, colours | `src/config/shop.ts`                 |
| Menu and options                                                                                | `src/data/menu.ts`                   |
| Cart and orders                                                                                 | `localStorage`, on that browser only |
| Photos                                                                                          | `public/images/`                     |

To pitch another shop, change the config, the menu and the photos. The pages stay the same.

## 6. Rules

- Prices are stored in sen, so RM14.90 is 1490. This avoids rounding mistakes
- Total = items + delivery fee. Pickup has no fee
- The footer says "Demo shop. Orders stay in this browser until you send them on WhatsApp."
- No halal claim unless a real client is certified
- The WhatsApp number is only used in the button link. It is not printed on the page, but anyone who taps the button can see it
- Photos are saved in the project, not loaded from doop.design

## 7. Build order

1. Set up the config, menu data and photos
2. Menu page
3. Item options and cart panels
4. Checkout
5. Order status and WhatsApp message
6. Test on phone and desktop

## 8. Done when

- [ ] The screens match Doop, apart from the list in `DESIGN.md` section 12
- [ ] A delivery order and a pickup order both work from start to finish
- [ ] Choosing an area shows the right address, times and fee
- [ ] A closed delivery time shows as tomorrow
- [ ] Delivery under RM20.00 is stopped with a clear message
- [ ] The Port Classic with double beef, extra cheese and the meal is RM29.90
- [ ] That burger with Onion Rings and Calamansi Lemonade is RM44.30 for pickup, and RM48.30 delivered to Klang town
- [ ] WhatsApp opens to 601164134572 with the order filled in
- [ ] The message shows the collection point for delivery, and the restaurant address for pickup
- [ ] The cart is still there after a refresh
- [ ] Empty cart and form errors both show clear messages
- [ ] It works at 360, 390, 768 and 1440 wide with no sideways scroll
- [ ] Every screen uses the same 12-item menu
- [ ] It is online with a link that opens on a phone
