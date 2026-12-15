# Changelog

## Landing page: link previews

- A link to stockpot.in shared on LinkedIn, WhatsApp, Facebook or X showed only "Stockpot": the page is drawn by
  JavaScript, which link-preview crawlers don't run, and the static `index.html` head held only a title. It now carries a
  meta description, Open Graph tags (`og:title`, `og:description`, `og:image` with its size and alt text, `og:url`,
  `og:type`, `og:site_name`) and Twitter card tags (`summary_large_image`). The server sends this same `index.html` for
  every path, so every page gets them.
- A 1200×630 preview image, `public/og-image.jpg` (served at `/og-image.jpg`): the headline, who it is for, "Launching
  soon · stockpot.in" and the demo kitchen's Dashboard. The wording promises nothing about existing customers.

## Demo kitchen refresh: done by the server

- The daily refresh of a stale demo kitchen (#135) did nothing on the website: it rewrote the demo's records from the
  browser in one batch, and the price history is append-only to the apps (`firestore.rules`), so Firestore refused the
  whole batch. The website now asks the server (`POST /api/demo/seed`, the same handler as the phone's
  `/api/mobile/demo/seed`, demo accounts only), which rewrites it in one transaction (`src/hooks/useDemoRefresh.ts`).
- A demo kitchen from before the set-up date was kept is also known by its name, as well as its settings email.

## Demo kitchen: set up afresh each day

- The demo's orders, bakes and stock are dated from the day the demo account was set up, and never moved on. Opened again
  on a later day (the browser stays signed in to it), the Dashboard's briefing showed yesterday as ₹0 sales, no orders and
  a loss of the day's fixed costs. A demo kitchen opened on a later day is now set up afresh, once a day: on the website
  when it loads, on the phone through the seed route on each launch (`demoKitchenIsStale` in `src/utils/demoData.ts`;
  the sample records `demoSeededOn`). Only a kitchen that is recognisably the demo's is ever refreshed, and only for demo
  accounts, so a real kitchen can never be touched.
- The web demo is now dated in the business's own time zone (it used the UTC date), as the rest of the app counts days.

## Demo kitchen: the AI features on ready examples

The demo never calls the AI (anyone can open it), so its AI features used to say "not available" and point to sign-up,
which is closed before launch. Each now runs on a ready example instead (`src/utils/demoAi.ts`, `src/hooks/useDemoAi.ts`):

- **Try the AI features** card on the demo Dashboard (`DemoAiCard`), opening each one with its example ready.
- **Fill from a message**: a Hinglish WhatsApp order from a demo customer (a 1 kg pineapple cake, eggless, with a message,
  6 muffins, ₹500 advance by GPay) fills a pre-order. **Fill from a note**: "24 croissants, 12 choc muffins, 3 atta
  loaves, 2 croissants burnt". **Read a recipe**: a notebook page for choco chip cookies made only from the demo kitchen's
  ingredients, costed at about ₹8 a cookie, with one line to check. **Promote**: a demo croissant photo made into a post
  with caption and hashtags in English or Hinglish (no styled photos in the demo). **Ask**: four questions (money made,
  best item, customers to contact, what's running low), answered from the demo kitchen's own figures.
- The saved readings are in the server's own format and pass its own checks; they go through the same form builders as a
  real reading. Ask's answers are built on the device from the same figures, so the numbers are always the demo's.
- A yellow **Demo example** note on each screen says what the example is, links to the waitlist, and offers **Put the
  example back**. A visitor's own message, photo or question is answered with a pointer to the waitlist; nothing is sent.
- Example images: `public/demo/recipe-cookies.webp`, `public/demo/croissants.webp`.

## Merging asks before it merges

- Pressing **Merge** on the merge screen now asks once more, in the same popup every delete uses: "Merge Chini into
  Sugar? Its stock, recipes and history move to Sugar, and Chini is deleted. This cannot be undone." with **Cancel** and
  **Merge** (`mergeWarning` in `src/utils/deleteWarnings.ts`). Cancel goes back to the merge screen; nothing is written
  until the popup's Merge is pressed.

## Inventory: merge two items into one

- **Merge** (`MergeMaterialsModal`, `src/utils/mergeMaterials.ts`, `useMergeMaterials`): from a duplicate's "Also in your
  inventory as …" or the merge button on any item. Choose the other item (those that look the same first; only items
  counted the same way: by weight, by volume or in the same unit) and which to keep (by default the one more recipes use,
  else the older). The screen says what will happen and nothing is written until **Merge** is pressed.
- The kept item takes both stocks in its unit (500 g joins 2 kg as 2.5 kg) and both stock batches, a cost averaged by
  stock, the sooner expiry, and the other's threshold, nutrition, allergens, GST rate and spoon/piece weights where it
  had none. Recipe and test-bake lines move across (one line where a recipe had both), as do what orders took, wastage
  records and the price history. The other item is then deleted.
- Written safely: the moved records first, in batches Firestore accepts, then the kept item and the delete together, so
  stock is never counted twice or lost; a merge that fails part way can be run again.
- **Reading a recipe (web and phone)** now finds an item however its name is typed (`src/utils/nameKey.ts`): "Cashews"
  is your "Cashew", "Cocoa powder" your "Cocoa Powder 250 g", and the same new ingredient typed two ways in two recipes
  is one new item, so reading recipes adds fewer duplicates.

## Inventory: duplicate warnings; CSV import updates instead of duplicating

- **"You already have this."** Typing a name in **Add Item** checks it against the inventory (`src/utils/duplicates.ts`):
  the same name however it is written ("Eggs" and "egg", "Butter 500 g" and "butter"), or names the kitchen table says
  are one thing ("Chini" and "Sugar", "Maida" and "All purpose flour"), says "You already have Sugar", with **Restock
  Sugar instead**; the button becomes **Add anyway**. A name that may be the same ("Butter" and "Amul Butter") is asked
  about. Adding is never blocked.
- **Duplicates already in the inventory are marked**: "Also in your inventory as Chini" under the name, a notice with
  the count and **Show them**, and a **Possible duplicates** status filter. While a name is being edited, items it may be
  are asked about too ("Same as Amul Butter?").
- **CSV import updates items already there** (`src/utils/inventoryImport.ts`), so importing a file twice doubles
  nothing. A row for an item you have updates its cost and threshold from the cells filled in (a cost per kg for an
  item kept in grams is converted, and goes into the price history); its stock is left as it is, since Restock adds stock.
  A row whose unit is of another kind, or that matches two items already, is skipped with the reason; a name twice in the
  file is one item, from its last row. The summary says what was added, updated, left and skipped.

## Every delete asks first

Deleting an inventory item, a menu item, an order or a test-bake session used to happen on one tap. Each now asks first, in
the app's own popup, and says what goes with it (`src/utils/deleteWarnings.ts`):

- **Inventory item**: names the recipes it will be taken out of, whose costs then stop counting it.
- **Menu item**: says how many of its orders are deleted with it, and that those sales leave the reports.
- **Order**: what it was and for whom ("12 × Croissant for Anita"); stock it took goes back. **Delete All** on a multi-item
  order asks once for all of it (`deleteOrders`) and deletes it in one write, where it used to ask in a browser box and then
  delete item by item.
- **Test bake**: its bases and fillings go back to stock.

The question is asked inside the delete actions themselves (the hooks), so any new delete button asks too. The popup's
button can be named for the action (`confirmLabel`, Delete unless given), ready for merging duplicate items.

## Quarterly price review

A food business cannot change its menu every time an ingredient price moves, so Stockpot now tells the owner about a slipped
margin at once, and suggests new prices together, every 3 months.

- **Margin drops are flagged straight away**, facts only: the Menu panel and the **Margin slipped** filter (was "Needs
  repricing"), the Dashboard card with the next review date, the morning briefing, and a phone notification, once per item
  until it recovers. The "Use ₹X" buttons are gone, and the Menu's Suggest tile now shows only on an item with no price yet.
- **Every 3 months, a strong prompt to raise prices.** The Dashboard says "Time to raise prices" until the review is done, with
  a matching briefing line and phone notification. The review screen (`PriceReviewModal`) lists every slipped item with a price
  already ticked, says what the margins cost a month going by real sales, and **Apply** saves it all in one batch. Afterwards it
  offers the updated menu to share.
- **Start early or skip.** **Review prices now** on the Menu counts as that quarter's review. **Keep all prices for now** records
  the review with nothing changed; the items stay flagged.
- **Dates.** Three months from the last review. An account that has never done one stores `firstPriceReviewOn`, the 1st of the
  next calendar quarter, once; worked out fresh each day it would move on every quarter and never arrive.
- **The AI.** `pricing.review` is in the snapshot. `suggestedPrice` is there only when a review is due, or in the chat, where the
  owner may ask what to charge. A cached briefing about a due review stops resolving once it is done, so the code-built one replaces it.
- **The phone.** Two new notification kinds, under the morning summary's switch and time. The review notification opens
  `/app?open=price-review` on the website.

## Landing page: more motion and parallax

- Soft, blurred colour shapes drift slowly behind each section and move at their own speeds as the page scrolls, with a
  faint dotted grid behind Features and How it works (`Backdrop`).
- Food icons float around the hero headline, each bobbing and moving at its own speed with the scroll (tablets and
  wider; none on a phone, where they would sit on the text). The hero photo lags a little behind the scroll.
- Feature pictures and the problem cards slide in from their side; a thin bar under the header fills as you read down.
- The header now stays at the top while scrolling, as it was meant to (the page's `overflow-x-hidden` had stopped it
  sticking; it is `overflow-x-clip` now), so **Join the waitlist** in the header is always in reach.
- The page's motion now lives in `src/components/landing/motion.tsx`. Scrolling is watched once for the whole page, and
  everything measures before anything moves, so the extra layers stay smooth. All of it is off for visitors who ask for
  reduced motion.

## Landing page: Join the waitlist every few sections

- A short line with a **Join the waitlist** button now follows the problem section ("Sound familiar?"), the second
  feature row ("Seen enough?", with the founding offer) and How it works ("Ready when it opens?"), so a visitor who is
  convinced part-way down does not have to scroll to the top or bottom. Shown only while `LAUNCHING_SOON` is on.
- The closing call to action leads with **Join the waitlist**; **Explore the demo kitchen** sits beside it.

## Waitlist: an email for each new sign-up

- Each new waitlist sign-up is emailed to `stockpot.app@gmail.com` (`WAITLIST_NOTIFY_TO`): the name, a WhatsApp link or
  the email, the business and city, when, and how many are on the list. Someone signing up again is not emailed again.
- Sent through Resend (`lib/email.ts`, `RESEND_API_KEY`); without the key nothing is sent. A failed email never stops
  the sign-up.

## Landing page: waitlist and founding offer; price hidden until launch

- **Join the waitlist** (`#waitlist`): name, WhatsApp number or email, and optionally the kind of business and city.
  Checked in the browser and again on the server (`src/utils/waitlist`, `POST /api/waitlist` in `lib/waitlistRoutes.ts`):
  a hidden field catches simple bots, each address may send 5 in a quarter-hour, and one entry is kept per number or
  email (signing up again updates it). Entries are in the Firestore `waitlist` collection, which no app can read or
  write; read them in the Firebase console.
- The header's **Launching soon**, the hero button and the pricing card's button now go to the waitlist.
- The price is hidden (`SHOW_PRICE = false` in `src/LandingPage.tsx`): the pricing card says **Pricing at launch** with
  a **founding offer**: the first 25 customers get a special discount (`FOUNDING_CUSTOMERS`). The FAQ adds "Is there a
  launch offer?".
- The privacy policy lists waitlist data.

## Landing page: Promote

- A fourth feature row, **Turn a photo of your food into a post**: an example post (one of the page's own photos, cropped
  to 4:5 and labelled "Example post", with a caption, hashtags, "Order on WhatsApp" and the Share and Style with AI
  buttons) beside what Promote does: take or choose a photo, ready for Instagram, caption and hashtags in English or
  Hinglish, Style with AI, and share in a tap.
- The pricing card lists Promote among what the plan includes.

## Landing page: the demo kitchen only, before launch

- **Sign In / Demo** is now **Try the demo** (and "Demo" on a phone). It, the footer link, the closing button and the
  pricing card's link all open a screen with one button, **Open the demo kitchen**, and no sign-in, sign-up or Google
  (`/app?demo`, `DemoOnlyScreen`). The page links nowhere else in the app.
- Owners who already have an account still sign in at `/app`, which is unchanged but no longer linked from the page.
- On launch day, `LAUNCHING_SOON = false` in `src/LandingPage.tsx` brings back Sign In / Demo with the trial.

## Landing page: ₹2,400 a month, launching soon

- The price is ₹2,400 a month.
- No trial is offered on the landing page for now: every sign-up button (top bar, hero, pricing card) says
  **Launching soon** and leads nowhere, and the page no longer mentions a trial or a card. The closing button and the
  FAQ point to the demo kitchen instead; **Sign In / Demo** still works. `LAUNCHING_SOON` in `src/LandingPage.tsx`
  brings the trial back on launch day.

## Promote: Styled photo (Gemini), in place of backgrounds

- **Style with AI** replaces the backgrounds. Choose a style (rustic table, bright and clean, café, festive, dark and
  moody, outdoors) and Google's Gemini image model turns the photo into a professionally shot one: the plate in that
  setting, better light, the food touched up (colour, sheen, detail), with nothing added, removed or reshaped. **As
  taken** goes back to the photo. The app asks the owner to check a styled photo before posting.
- 8 styled photos a day and 8 a month (`AI_STYLE_DAILY_LIMIT`, `AI_STYLE_MONTHLY_LIMIT`); the screen says how many are
  left, and going back to one already made is free. The style is made in the shape chosen.
- Needs `GEMINI_API_KEY` on the server. `GEMINI_IMAGE_MODEL` picks the model (default `gemini-3.1-flash-image`, about
  6.7 US cents a photo).
- Photoroom is removed: `PHOTOROOM_API_KEY` and the cut-out and scene limits are no longer read.
- The phone app needs a new build to show it (no new native modules).

## Promote: backgrounds

- Under the photo, **Background**: six plain colours (white, cream, blush, sage, sky, charcoal), drawn as a soft
  gradient with a gentle shadow under the food, and six **AI scenes** (wooden table, marble, café, festive, banana leaf,
  outdoors) painted by Photoroom. The picture icon goes back to the photo as it was.
- The food is always the photo's own: Photoroom cuts it out and paints the scene, and the server lays the original
  food back on top, so only what is around it changes.
- The food is cut out once per photo (the mask is reused for every other background), and each background made is kept
  while you are on the screen, so switching between them is free.
- Limits: 20 cut-outs a day (`AI_CUTOUT_DAILY_LIMIT`), and 8 AI scenes a day and 8 a month (`AI_SCENE_DAILY_LIMIT`,
  `AI_SCENE_MONTHLY_LIMIT`); the screen says how many scenes are left. Plain colours use no allowance once the food is
  cut out.
- Needs `PHOTOROOM_API_KEY` on the server; without it there are no background choices. A free `sandbox_` key works and
  watermarks the images.
- The phone app needs a new build to show the choices (no new native modules).

## Promote: posts for Instagram from a photo of your food

- A new section, **Promote**, on the website (in the sidebar; the megaphone at the top on a phone browser) and in
  Stockpot Quick (a tab). Take or choose a photo of something you make: it comes back brighter and with the colour
  cast of the kitchen light mostly taken out, with a caption and 8 to 12 hashtags, in English or Hinglish.
- Choose **Post** (4:5), **Square** or **Story** (9:16, also right for WhatsApp Status); the crop keeps the food in
  frame. **Before** shows the photo as taken. Edit the caption, tap a hashtag to leave it out, and add or leave out
  "Order on WhatsApp" with the business's phone number.
- **Share** opens the share sheet with the photo and copies the caption to paste in Instagram; **Save photo** on a
  computer. **Write another caption** asks again.
- The food is never redrawn: the model only reads the photo and writes the text, and the photo is improved by code.
  Photos are not kept. 15 a day (`AI_PROMOTE_DAILY_LIMIT`); captions by Claude Sonnet 5.5, about 1.5 US cents a post.
- The phone app needs a new build (it adds `expo-sharing`, `expo-clipboard` and `expo-file-system`).

## R&D Lab: bases and fillings in a session

- An R&D session can use bases, fillings and other items you keep in stock, beside raw materials: **+ Add a base or
  filling** (bases and fillings first, then the Menu; items made when ordered have no stock and are left out). The
  amount has a unit beside it: pieces, g, kg, ml or litres. For one made by weight g or kg only changes how it is
  typed; choosing g or kg for one saved in pieces counts it by weight, with the same one question as on the Menu
  (its stock is cleared), and the number typed carries over (300, then g, is 300 g).
- What is used is taken from the item's stock, as making an item takes its parts; changing the amount takes or gives
  back the difference, and removing the line or deleting the session puts it all back.
- It is costed at what its ingredients cost (as on the Menu), in the session's cost, the R&D figures and the R&D
  expenses on the Dashboard.
- Data: `RecipeExperiment.parts` (`ItemPart[]`); `experimentCost` takes the menu; `restartExperimentPart` sets the
  amount after the item's unit changed.

## A new item opens where you can see it

- **Add Menu Item** and **Add base or filling** put the new item at the top of its tab, opened, scroll to it, and
  select its name so you can type over it. Before, with a few items already there, it opened below the screen and the
  button seemed to do nothing. A search or margin filter that would hide it is cleared.

## Recipes & Menus: Menu, and Bases and fillings

- Recipes & Menus has two tabs, each with a line saying what it holds: **Menu** (what you sell: prices, margins and
  sales) and **Bases and fillings** (made ahead to go into what you sell; not sold on their own), with how many items
  each has. It opens on the Menu, or on the tab of the item being opened.
- The headline figures, margin filter, sales period and What if… are on the Menu tab only. Search covers the tab you
  are on and says how many more match on the other ("2 more in Bases and fillings"); click it to go there.
- **Add** adds to the tab you are on: **Add base or filling** makes a new item already off the menu. Turning **Sold on
  the menu** off or on moves an item between the tabs, and the screen follows it.
- Log Production Run groups the items into Menu and Bases and fillings.
- The two tabs look like buttons, side by side, the one you are on in teal, with an icon each on wider screens.
  On a phone the text is a little smaller so both stay on one line.
- The two tabs look like buttons, side by side, the one you are on in teal, with an icon each on wider screens.
- The two tabs are large buttons (teal for the one you are on), with an icon each on wider screens.

## The unit beside One batch makes always works

- The dropdown did nothing for an item already saved in pieces: missing for one sold on the menu, refused for one used
  in a cake, and locked in Read a recipe for a recipe going to an item on the menu. It now always works, and says what
  changes first: an item sold on the menu is taken off it (selling by weight comes later), stock counted in pieces is
  cleared, and items that use it keep their numbers in the new unit ("Truffle Cake uses 0.15 pieces of it: that will
  read 150 g"). On the Menu this is one question; in Read a recipe it is a note, and Save does it.
- Data: a recipe import item for an item on the menu can carry `countedIn` ('kg', 'l', or null for pieces).

## One batch makes: a number and its unit

- **One batch makes** now has a unit beside it: pieces, g, kg, ml or litres, in Read a recipe (web and phone) and on the
  Menu. The unit is what the item is counted in, and it is carried through to what is saved: 1.5 with kg is a batch of
  1.5 kg, counted by weight, its recipe per kg; changing the unit keeps the number (1.5 pieces becomes 1.5 kg).
  "Makes 800 g" in a recipe fills in 800 and g. The separate **Counted in** choice is gone: this replaces it.
- Read a recipe says what the amounts are for ("Each amount below is for 1 kg" or "for one piece").
- A sold recipe set to kg is flagged: selling by weight is not available yet. A recipe going to an item already on the
  menu keeps that item's unit, and says so when the recipe gives a weight but the item is counted in pieces.

## Made by weight: batch size in grams

- For an item counted in kg (litres), **One batch makes** is typed in grams (ml), as recipes say it: 400 for a ganache
  that makes 400 g, kept as 0.4 kg. Typing 400 into a box in kg made the batch 400 kg and divided the recipe by 400
  (0.375 g of chocolate per kg). With the batch set, **Yes, make it for 1 kg** turns a recipe written for the batch into
  one per kg (150 g chocolate in a 400 g batch becomes 375 g).
- Switching an item to kg (or back) turns its recipe back into the whole batch and clears the batch size, which cannot
  carry over (4 bases are not 4 kg).
- Read a recipe: a recipe whose yield is a weight always asks what it is for (it used to be taken as sold, in pieces,
  when the reader did not see it as a component), and **One batch makes** is in grams for one made by weight (web and
  phone). Its number boxes now keep a decimal point while it is typed ("4.5" could not be typed a key at a time).

## Things made by weight: ganache, custard, whipped cream

An item made for other items can now be **Counted in** pieces, **kg** or **Litres** (Recipes & Menus, in its recipe).
Counted in kg, its recipe is for 1 kg, its stock and batches are in kg ("One batch makes 0.8"), its cost is per kg, and a
cake uses it in grams: **Add a made item** › Ganache › 150 g. Logging the cakes takes 150 g each from the ganache's stock,
and the cake's cost includes 150 g of it.

- **Production:** a ganache is logged in kg or batches, with what actually came out in kg ("50 g short").
  The Production screen shows it as 750 g / 1.2 kg, and leaves it out of the unit counts.
- **Read a recipe:** **Made ahead and kept** has **Counted in**. "Makes 800 g" is read as 0.8 kg (never 800 pieces); if
  the recipe gives no yield, the ingredients are added up and offered ("The ingredients add up to 800 g. Use 800 g").
  **How much goes into one** is in grams. Same on the phone.
- **Phone production:** a ganache is shown in grams and kg; a count of pieces of it is left out with a note (batches
  work as before).
- Only items made for other items can be counted by weight for now; selling by weight (paneer by the kg) comes next.
  The unit can be changed while nothing uses the item; stock counted the old way is cleared, once you agree.

Data: `MenuItem.countedIn` ('kg' or 'l'). The server must be redeployed and the phone needs a new APK.

## Eggs start in pieces

Adding a material called Eggs (or egg, anda, अंडा) in **Stock / Inventory** now picks **pcs (pieces)** as its unit, so
"2 eggs" in a recipe stays 2 eggs. The unit follows the name only until you choose one yourself. The recipe reader already
suggests pieces for a new egg material; both use the same list of things that are counted, not weighed
(`isCountedByThePiece` in `src/utils/kitchenMeasures.ts`). Web only.

## Email verification, and saying why AI is not available

- Signing up with an email and password now sends a verification email. Until the address is verified, **Settings › User
  Account** shows **Your email isn't verified** with **Send verification email** and **I've verified it** (which refreshes
  the sign-in, so AI access follows straight away). Google accounts come verified; the demo kitchen is never asked.
- Where AI is not available but the owner can do something about it, the web app says why instead of hiding the feature:
  **Read a recipe** shows the reason, and the Add Order and Log Production forms show it where the message box would be.
  An unverified account is told to verify its email; an account without a plan is told to take one; the demo is told to
  sign up. Ask your business and the briefing still stay hidden.

Why: the AI allow-list counts an email only once it is verified, and the app never sent the verification email, so
allow-listed email-and-password accounts were turned away with nothing on screen to say so. Web only; nothing to redeploy
on the server and no new APK.

## Recipe reader: bases made ahead and kept

When the recipe reader finds a component (a sponge base, a ganache, whipped cream), there are now three choices, on the
web and on the phone: **I sell it**, **Mixed into another item each time** (what "part of another item" did: its
ingredients are written into that item's recipe), and **Made ahead and kept**:

- It is saved as its own item, not sold on the menu, with **One batch makes** (decimals, prefilled from the recipe) and its
  recipe per piece. If an item of the same name is on the menu, it can replace or add to that item's recipe instead.
- **Used in** (optional): a sold recipe on the same page, or an item already on the menu, with **How many go into one** (0.5
  for a half-kg cake). The cake gets it as a part (an item already on the menu keeps its other parts; the same part's
  quantity is replaced), and its card shows "+ 1 Sponge base (made ahead)" in its cost.
- A sold recipe can be ticked **Made when ordered**.
- Everything is saved together. An item can never end up inside itself (refused, with a message). A new item is priced at
  its cost with its parts.

Data: a recipe import item can carry `key`, `notForSale`, `madeToOrder` and `parts`. The phone needs a new APK.

## Things made when they are ordered

A cream cake assembled on a base when it is ordered, a thali, a gift hamper: an item can now be **Made when ordered**. Its
recipe is recorded once; every sale takes exactly what it is made from, with no production run to log first.

- **Recipes & Menus:** a **Made when ordered** switch for items sold on the menu (with a **Made to order** badge). Turning it
  on while some are on the shelf asks before clearing them (cancel to sell those first). Its batch size is hidden.
- **Add Order:** no "Not Enough Stock" for it. Each row shows what it will take, with what is there ("1 Sponge base (5
  there) · 150 ml Whipping cream"); short amounts are warned and it still saves, going below nothing, as production does.
  An order from stock takes the ingredients and parts when it is saved; a pre-order takes them when handed over (costs
  re-stamped then, as before). The order keeps what it took (`taken`), so **deleting**, **resetting a day** or **changing
  the item or quantity** gives exactly that back, whatever the recipe says by then. Mixed orders work line by line.
- **Production:** made-to-order items are left out of Log Production Run and of **Fill from a note** (named in a note); the
  production plan refuses them, on the web and the phone.
- **Money and forecasts:** profit is unchanged (orders are stamped as before). The Dashboard shows what made-to-order sales
  used in their own ingredients beside production spend. Reorder suggestions and the AI's "running out soon" count what
  these sales took.
- **Phone and server:** orders and hand-overs take the ingredients and parts the same way; the order preview shows no shelf
  for these items and a note when something would go short; Upcoming never calls them short of finished stock. Shopify and
  Odoo imports take ingredients for them. No new APK needed.
- **Demo kitchen:** the Pineapple Cream Cake is made when ordered; Ananya Rao's 2 cakes took their cream, pineapple and two
  bases. **Help:** a new topic, "Things you make when they are ordered".

Data: one optional field on a menu item (`madeToOrder`) and one on an order (`taken`: materials in their own units, parts,
and what the materials cost). Existing orders and items are unchanged. The logic is in `src/utils/madeToOrder.ts`.

## Batches, and what actually came out

For things made in batches (sponge bases from one mix of cake gel, cookies by the tray, paneer from a pot of milk), an item
can now say how many one batch makes, and a production run records what actually came out:

- **Recipes & Menus:** a recipe has **One batch makes** (4.5, 24…) and shows what one batch costs. The recipe stays per one
  piece; when a batch size is first set, Stockpot offers to divide a recipe typed in for the whole batch. Once runs are logged
  in batches, it says what they made on average against the size set, with **Use 4.2**: one batch keeps the same ingredients,
  so the recipe (and parts) are rescaled and each piece carries its true cost.
- **Log Production Run:** an item with a batch size is counted in **Batches** (or switch to **Pieces**), with what that makes.
  Each row has **Actually made** (open by default for batches, **Came out different?** otherwise), for any number of items,
  replacing the single-item yield section. Quantities take decimals. What came out may be up to 3 times what was planned.
  **Fill from a note** reads "2 batches of sponge, got 8" (batches into pieces from the item's batch size; one without a
  batch size is left out with a note), and waste for several items is now placed on each row.
- **Profit:** what a run came out short of is **Lost in production** on the Dashboard breakdown, at its planned cost per
  piece, and taken off profit and True profit (a batch that went further is **Gained in production**). It is in the chart,
  the AI snapshot and the phone's Today figure too. The Production log shows batches, extra pieces and each run's real cost
  per piece.
- **Recipe reader:** what one batch makes is kept as the item's batch size (a new item, or one whose recipe is replaced), and
  may now be 4.5. **Phone:** "Made 2 batches of sponge, got 8" works by voice; a yield above what was planned is accepted.
- **Demo kitchen:** the Vanilla Sponge Base makes 4.5 a batch; its two batches came out one short. **Help:** a new topic.

Data: one optional field on a menu item (`batchMakes`) and one on a production run (`batches`); `quantityYield` may now be
more than `quantityProduced`. Existing runs whose yield was below what was made now count that difference as lost in
production. The logic is in `src/utils/batches.ts`.

## Items made from other items: bases, fillings, hampers

A bakery that bakes sponge bases ahead and turns them into cream cakes can now say so. Any item can be used in another item's
recipe, and an item can be marked as not sold on the menu:

- **Recipes & Menus:** a recipe has a new section, **Made from other items**, with **Add a made item** (1 base for a 1 kg cake,
  0.5 for a half-kg). **Sold on the menu** can be turned off for a base or filling; it then sits under **Made for other
  items**, shows where it is used and how many are in stock, and stays out of Add Order, the shared menu, the phone's order
  reading and the margin figures. A base used in other items cannot be deleted until it is taken out of them.
- **Costs** count an item's parts everywhere: cost and margin, order stamps, drift and repricing (a rise in cake gel is
  named in every cream cake's alert), What if…, nutrition and "cost incomplete".
- **Production:** making a cream cake takes its base from the base's stock (and its cream and fruit from materials); the
  form says how many bases each row takes and warns when there are not enough (it still saves, as for a short ingredient).
  Deleting the run puts the bases back. Production spend counts each ingredient once (`runSpend`), so the cream cake run
  does not count the base again; the same goes for Wastage's loss against production.
- **Phone:** making items with parts works by voice, with a short base reported like a short material; the order reader
  leaves out bases. **Demo kitchen:** a Vanilla Sponge Base and a Pineapple Cream Cake built on it. **Help:** a new topic.

Data: two optional fields on a menu item (`parts`, `notForSale`) and two on a production run (`partsUsed`, `partsCost`);
nothing existing changes. The logic is in `src/utils/itemParts.ts`.

## Help, on the website and in Stockpot Quick

Both apps now have a Help section, written for the owner, from one list of topics (`src/utils/helpTopics.ts`) so they cannot
disagree:

- **Website:** **Help** in the sidebar, or the **?** in the top bar on a phone-sized screen (where it takes the sign-out button's
  place; sign out stays in More › User Account). A search box, the topics by section (getting started, stock, recipes and menu,
  production and wastage, orders and payments, profit and costs, settings, common questions), and the phone app's topics marked
  **Phone**. On a wide screen a topic opens beside the list.
- **Phone:** the **?** at the top of Today, and **Settings › Help**. Its own topics first (voice, pre-orders, getting paid,
  notifications, reading a recipe), then what is done on the website, with the same search. Needs a new APK.

Button and screen names are bold in the text; when one is renamed, its help needs the new name too.

## Read a recipe on the phone

Stockpot Quick can now read recipes, as the web's Recipes & Menus tab does. **Read a recipe from a photo** on Today opens it:
take a photo of a notebook page, a printout or a screenshot (up to three pages), choose photos from the gallery, or type the recipe.
The check screen shows one card per recipe, with every ingredient matched to a material and worked out for one item; anything it
needs to know (how much a cup of something weighs, whether whipped cream is sold or part of a cake) is asked in place, and Save adds
the recipes to the menu. It is the same reader and the same daily and monthly limits as the web, and the same check-screen logic
(`src/utils/recipeDraft.ts`), so a recipe costs the same whichever way it was read.

- Server: `GET /api/mobile/recipes/setup` (materials and menu for the check screen), `POST /api/mobile/recipes/read` (the web's
  recipe reader, 10 MB body) and `POST /api/mobile/recipes` (save, via `planImportRecipes`, checked again against the stored
  materials and items; `lib/quickRecipes.ts`).
- Phone: photos are shrunk to 1600 px JPEG on the phone before they are sent (expo-image-picker, expo-image-manipulator; the
  camera permission is asked only when a photo is taken). Needs a new APK; the server part goes live with the Render deploy.
- Shared code: `src/types/index.ts` no longer imports from a web component (the production run's types moved into it), so plain
  logic that uses the app's types can be shared with the phone. The material chooser's "new material" and the question wording
  are now in `recipeDraft` (`chooseLineMaterial`, `questionPrompt`) for the web and the phone alike.

## Settings: the brand colour picker is easier to use

In **Settings › App Customisation**, the custom colour was a small square that only said what it was when hovered, and
choosing a colour with it showed no sign of being chosen; on phone browsers without a colour picker it was a tiny text box.
The brand colour now has its own picker (`src/components/BrandColourPicker.tsx`):

- The swatches and a rainbow **+** circle, which opens the device's colour picker. The chosen colour is ringed and ticked,
  a custom one included (the **+** circle then shows it).
- **Or type a colour code**: a hex code such as `#C0392B` or `c0392b`, taken on Enter or when the box is left; anything
  else is refused and the box goes back to the current colour.
- **Buttons look like this**: a button in the colour as the app draws it. A colour too light for white text is darkened a
  little in the app; the picker now says so, with the colour used.
- The colour still shows at once, and is kept with **Save Changes**; the help text says so.

The phone APK steps in `mobile/README.md` use `%LOCALAPPDATA%` for the Android SDK, write `android\local.properties`, and
list the "SDK location not found" fix.

## Phone: a sent bill shows as sent, with Mark as paid, and a reminder after two days

Sending a bill from the phone left nothing behind: the Send button stayed, so it was not clear what had gone out. Now, once a bill
or statement has been shared (from Payments due, Today's To collect, an Upcoming card, the order just saved or the hand-over), the
phone tells the server (`POST /api/mobile/bills/sent`), which stamps `billSentAt` on that customer's unpaid orders:

- **For two days** the customer's card says **Bill sent today, 3:15 pm**; Send gives way to **Mark as paid** (with a small **Send
  again** in case it did not go), and To collect shows **Sent**.
- **Still unpaid two days later**, the owner gets one notification ("Priya has not paid yet", or several at once), during the day,
  and the button is back as **Send reminder** (**Remind** in To collect). Sending again starts the two days again. The
  notification has its own switch, **Unpaid bills**, in phone Settings (on by default); a phone built before it keeps the choice.
- **Mark as paid** is new: a sheet that records everything the customer owes as paid by UPI, cash or card in one tap.
  **Paid a different amount?** opens the Payment screen as Got paid did.

A customer counts as billed only when every unpaid order of theirs was in a sent bill, so a new order brings Send back. Paid and
cancelled orders are never stamped. Needs a new APK; the server part goes live with the Render deploy.

## Read a recipe: recipes from a photo or text, on the web

**Recipes & Menus** has a **Read a recipe** button (where AI is available). The owner adds a photo of a notebook page, a
printed recipe or a screenshot (up to three pages, for a recipe that runs over), or types or pastes the recipe. The recipe
reader reads every recipe on the page and shows a check screen, one card per recipe:

- each ingredient matched to a stock material (by name, Hindi words included: chini is sugar, makhan is butter), or shown as
  a **new material** to be created, with an optional price (one new material per name, across all the recipes);
- each amount worked out for **one item**: recipes are written per batch ("makes 12"), so the batch is divided, and the
  reader asks when it does not say;
- cups and spoons turned into grams with typical weights (a cup of maida about 125 g, a teaspoon of garam masala about 2 g;
  ground spices 2 to 3 g a teaspoon), shown and changeable. Staples use their standard weight. Anything else whose guess
  could move an item's cost by more than a little (a cup of chocolate chips) is asked, with the typical weight suggested, and
  the answer is remembered on the material. A katori, glass or handful is always asked. A pinch is left out, unless it is
  something dear like kesar;
- a recipe that looks like part of another (whipped cream, ganache, custard) asks whether it is sold on its own or is part
  of an item, and how many items one batch covers; its ingredients are then added into that item's recipe;
- a recipe named like an existing menu item replaces that item's recipe, or adds to it, or saves as new, as the owner chooses.

Nothing is saved until every question is answered and the owner presses Save; everything is then written together. New
materials have no stock, and those without a price make their items show **Cost incomplete** in the Menu tab until a price is
added or the first restock sets one. Photos are shrunk in the browser before sending and are not kept.

The recipe reader alone uses **Claude Opus 5.5**, which reads handwriting well; every other AI feature stays on Claude Haiku 4.5.
Limits: **15 recipes a day and 75 a month** per account (`AI_RECIPE_DAILY_LIMIT`, `AI_RECIPE_MONTHLY_LIMIT`); a page of
several recipes counts each one, and a reading counts four against the server's global daily total.

Not done yet: the phone app's camera screen, and a run of real recipes (typed, Hinglish, WhatsApp forwards, handwriting in
English and Hindi) through the real model before opening it beyond the AI allow-list.

## Fixed costs count up to today, as sales do

A view that runs past today (this month, this week) counted sales up to today but fixed costs for every day of the period, so on
the 10th of the month the Dashboard set the whole month's rent and salaries against 10 days of sales, and true profit looked far
worse than it was until the month ended. `financialsForRange` now counts fixed costs up to today too (the same `today` that already
stops orders), so this month on the 10th carries 10 days of overheads. A finished month carries all of them, a period that has not
started none, and the figures without a `today` are unchanged. The Dashboard's fixed-costs line says "up to today" when the period
runs past it. This also applies to the trend chart and the AI's snapshot, which use the same sum. On
the demo, this month's true profit is now ₹8,934 (it carried overheads for days not yet reached).

## Demo: overheads that suit a home bakery

The demo sandbox's overheads were a shop's (₹31,500 a month: rent, power, a full-time helper) and applied to every month back to
the beginning, against a demo that only has a week of orders. With true profit now the Dashboard's headline, the demo's monthly
view led with a ₹20,466 loss and its trend chart showed months of costs with no sales. The demo now has a home bakery's overheads
(gas and electricity ₹2,500, a part-time helper ₹6,000, phone and internet ₹800), starting on the day of its first order. On the
demo, today shows a true profit of ₹1,511 (50% of sales), the week ₹8,934 (49%) and the month ₹2,934 (16%). A test checks that
each view stays in profit. Only the demo data changed; real accounts are untouched.

## Dashboard: from sales to true profit

The Dashboard showed a dozen-odd tiles side by side (Net Profit, True Profit, Avg Order Contribution, Cost of Goods Sold, Production
Cost, Fixed Costs, Payment Fees and more), and it was not clear which was the real answer or how they related. It now leads with **True profit**: what the business kept after every cost,
including payment fees and fixed costs, with its share of sales. Beside it, **From sales to true profit** lists each step: sales
(after discounts), plus advances kept, minus ingredients and packaging, couriers and wastage, equals **Profit before overheads**
(what was called Net Profit; the figure is unchanged), minus payment fees and fixed costs, equals true profit. Each line has a bar
and its share of sales, and a step that is zero is left out. With no fixed costs set, a note says so and links to Settings, so a
true profit that looks high is not mistaken for the full picture. The trend chart shows Sales, All costs and True profit. The
production card shows what was spent making stock, and says why it is not taken off profit (it is counted when the stock is
sold, inside ingredients and packaging). No sums changed: the lines come from `profitSteps` in `src/utils/profit.ts`, built from
the same `financialsForRange` figures as before.

## Settings: the brand colour now colours the app

Picking a colour in Settings › App Customisation did nothing to the app: it set a CSS variable (`--primary-color`) that nothing
read, and since the Settings redesign the colour was only used on shared nutrition cards. It now themes the app: the
`--color-primary` family that every `bg-primary` / `text-primary` class reads (primary, its hover shade, the light tint and the
canvas tint), worked out in `src/utils/themeColour.ts`. Three safeguards: the old default green (#10b981), which every account
was saved with, means "not chosen" and keeps Stockpot teal, so nobody's app changes colour unless they pick one; a colour too
light for white text is darkened just enough to read (4.5:1) in the app, while the nutrition cards keep the colour as picked; and
the theme is removed when the app closes, so the landing page keeps its own colours. The swatches drop the old default and add a
blue and a purple; new accounts start on Stockpot teal.

## Online payments, step 3: "I've paid by UPI", and payments that settle by themselves

**Owners with only UPI.** A customer who pays a bill by UPI pays the owner's UPI ID directly, and nothing tells Stockpot it
happened. The public bill page now has an **I've paid by UPI** button under the UPI one. Tapping it marks nothing paid: it keeps the
customer's word as a claim on the bill's unpaid orders (`paymentClaim` on each: when, and what the bill asked for), tells the
owner's phone once ("Priya says they have paid · ₹1,300 by UPI for INV-…"; tapping it opens Payments due), and thanks the customer.
A second tap within half an hour changes nothing. The owner sees **Says they paid ₹1,300 by UPI · today, 2:15 pm** on the customer
in Payments due (and a SAYS PAID mark in Today's To collect), checks their UPI app, and taps **Confirm received** (those orders are
marked paid by UPI, with the UPI fee) or **Not received** (the claim goes and they stay unpaid; the customer can say so again). The
web shows the same in Payments pending, where Confirm received opens Mark paid with UPI chosen. Marking orders paid or unpaid in any
way clears a claim on them. The bill page's form posts only to this site (`form-action 'self'`).

**Owners with a gateway.** Payments due now asks the gateway about card payments started from a bill before it lists who owes, so a
customer who paid and closed the page without coming back shows as paid (at most 8 bills, links under about a day old, at most 5
seconds; anything slow is left for the next look).

**Phone Settings** has a Customer payments section saying whether bills ask for UPI and which card payments are set up (Razorpay,
Cashfree, test keys, or a pasted link), with where to set them up on the web.

New endpoints: `POST /bill/:token/claim` (public), `POST /api/mobile/payments/claim` (`{ customerKey, action: 'confirm' | 'dismiss' }`,
needs an Idempotency-Key) and `GET /api/mobile/payment-setup`. Needs a Render redeploy and a new APK (the phone screens changed).

## Developer guide

A new set of pages for a developer picking the project up, in `docs/developer-guide/`: where to start and how to run and check it, the
architecture and who is trusted, the Firestore data model and security rules, the web app, the money maths and "plans", the server and
its routes, the AI features and the rule that the model never writes a number, Stockpot's own billing and the owners' card payments,
the phone app, and testing, CI, environment variables, deployment and troubleshooting. It also records what is known not to work yet or
has never run against a live service (the Shopify callback's unsigned `state`, the payment gateway clients, the Razorpay subscription flow),
and that nothing loads `.env.local` for you. Documentation only; no code changed. `docs/ARCHITECTURE.md` and the README now point to it.

## Landing page: the "who it's for" line stands out

The first line of the hero ("For home bakers, home chefs, tiffin services and small cloud kitchens") is now a solid teal pill with
white text, about 18 px on desktop (it was 12 px in teal on white), so a visitor sees straight away who Stockpot is for. On a phone it
wraps onto three lines in a rounded box rather than a squeezed pill. Words unchanged.
## Landing page: new copy and four infographics

The landing page follows the website content update. The words are shorter: the feature bullet lists are gone, each feature is a
title and one line, and four infographics now do the explaining. They are built as HTML and CSS (not images), so the text stays
sharp and the layout reflows: **Same price. Smaller margin.** (a Butter Croissant's margin falls from 62% to 53% when butter rises
30% and is back to 62% at the suggested ₹185) under the problem headline; **From a WhatsApp message to paid in full** (Anita's
₹2,520 pre-order, ₹500 advance, a UPI QR for the ₹2,020 balance) and **₹1,200 in sales. ₹603 made.** (the costs of one order, bar by
bar) in the features; and the four steps as a flow, with what passes between them and a line on re-costing when a price changes. Every
bar width is worked out from its figures and checked in tests, and each picture has a text alternative that states the figures.
They adapt to the width of the space they sit in, so the same graphic works full width, in half a row and on a phone. New wording:
the hero eyebrow and supporting line, "See how it works" instead of "Explore Kitchen Tour", the problem headline ("Still not sure
what you made?"), the three feature rows, two short cards and a line about India, and the closing headline. The two phone
screenshots are retired (the first infographic tells that story), so `phone-order.webp` and `phone-bill.webp` are removed. The trial
length on the page is always the shared `TRIAL_DAYS` setting (45), not the 14 days in the content brief, so the page matches what
checkout gives. The hero photo and the laptop screenshot are the existing ones until new demo-kitchen captures are supplied. Web
only; needs a redeploy.

## Landing page: new layout

The landing page has the layout of the Stitch redesign; every word on it is unchanged. What moved: a warm tinted hero with a
photo that tilts toward the mouse, a floating "Made ₹743.04" badge and a slow glow; warm and cool tinted bands between the
white sections; the four feature steps in boxed cards beside the screenshots (steps 03 and 04 share one card, the two phones
sit side by side, the laptop is in a dark window frame); the food photo and the closing photo drift a little as they scroll past;
the four steps are cards with a large number; the pricing card is narrower, tilts and has green ticks; the FAQ is two columns
(one answer open at a time, as before); the closing call to action runs the full width over a dark photo; and the footer is dark.
The header gets a shadow once the page scrolls. The redesign's own copy was not used (it made claims the product does not back
up, such as "Kitchen Margin OS" and "+ 18% GST", which the landing page tests rule out). All the motion is off for visitors who
ask for reduced motion. Web only; needs a redeploy.

## Online payments: Settings screen (step 2 of 3)

Settings, Business & GST now has an **Online payments** card, next to Payment fees. The owner chooses Razorpay, Cashfree or
"another gateway (payment link)", enters the gateway's keys (the secret is a password field, with a note on where in the
gateway's dashboard to find them) and taps **Save and check keys**: the server checks them with the gateway before keeping them.
After that the card shows which gateway, whether the keys are for its test service ("Test mode", with a reminder to try a ₹1
bill and then swap in live keys) and only the last four characters of the secret. It has **Test connection**, **Replace keys**
and **Remove** (with a confirmation). The secret is cleared from the screen the moment it is saved and is never filled back in.
On a server with no `PAYMENT_SECRETS_KEY` the key forms say so and stay off, while a pasted payment link still works. The card
saves on its own, not with the page's Save button. The shared Settings building blocks moved to `components/settingsParts.tsx`.
Web app only; needs the step 1 server change and a redeploy; no new APK.

## Online payments: server (step 1 of 3)

Owners can now have customers pay a bill by card or online through their **own** Razorpay or Cashfree account. This step is the
server only; the Settings screen (step 2) and the phone app's status (step 3) come next, so nothing changes for anyone until a
gateway is saved. New: `GET/PUT/DELETE /api/payments/gateway` and `POST /api/payments/gateway/test` (signed in, CSRF-checked;
the keys are checked with the gateway, kept encrypted with the new `PAYMENT_SECRETS_KEY` setting in a server-only collection,
and never returned, only the last four characters of the secret); and on the public bill page a **Pay by card or online**
button, `GET /bill/:token/pay` (makes a payment link for what is owed right now, from the server's own reading of the orders,
and reuses one already made for the same amount) and `GET /bill/:token/return`. Paying marks the orders paid by card, with the
card fee, but only after the gateway itself says the link was paid in full; nothing on the customer's return is trusted, and it
happens once. A bill that is paid in full says so and drops its pay buttons. The owner sets up no webhook. "Other" gateways can
paste a payment link, shown as a button, which cannot be marked paid automatically. The gateway clients were written without
access to Razorpay's or Cashfree's docs or test services, so use test-mode keys and a ₹1 bill before relying on it. Needs a
redeploy and `PAYMENT_SECRETS_KEY` on Render.

## Stockpot Quick app: invoice as a short message and a link

The WhatsApp invoice (Send invoice, and Send statement on Payments due) is now a short summary with the link to the bill online
on a line of its own, so WhatsApp shows a preview card: who it is from and what is due ("₹1,300.00 due. Tap to view the bill and
pay."). The message gives the total, any advance and the balance due in bold; the items, the UPI button and, later, a card button
are on the page. If the link could not be made, the message is still the full itemised invoice, as before, with the UPI ID. A bill
that is paid in full says so and links only to the bill. The bill page carries `og:title` and `og:description` for the preview (the
business name and the amount, never the customer's name). Needs a redeploy; no new APK.

## Security: dependency updates

`npm audit fix` (lockfile only, no version ranges changed in `package.json`) cleared the critical issue (`proxy-addr`, via
Express) and all nine moderate ones (`qs`, `body-parser`, `uuid` and the Google Cloud client chain behind `firebase-admin`, among
others), plus `undici`, `brace-expansion` and `source-map-js`. Express is now 4.22.3. Five high findings remain, all in the
browser `firebase` package's `@grpc/grpc-js` and the dev-only rules test helper; the only offered fix downgrades `firebase` to 9.14,
which is not a safe change, and `@grpc/grpc-js` is not used by the browser build. Typecheck, the 2,115 tests and the production build pass.

## Fix: Send invoice failed for a business with no logo

Send invoice (and Send statement, and "view bill online" generally) answered "Stockpot had a problem" for any business without a
logo, a UPI ID or a customer name on the order. The stored bill left those fields `undefined`, which Firestore's Admin SDK
refuses to save, so making the bill link threw. The snapshot is now stored without missing fields, and the bill tests'
stand-in database refuses `undefined` as the real one does, so this cannot slip past them again. Needs a redeploy; no new APK.

## Stockpot Quick app: payments due

Orders that are owed money are now reachable from the phone. The "N payments pending" line on Today (which did nothing when
tapped) opens a new **Payments due** view on the Upcoming tab, and Today gets a **To collect** card with the three who owe
most, each with a **Send** button. Until now only pre-orders were listed in the app, so an ordinary pay-later order had no
Send invoice button anywhere. Each customer's card shows what they owe, how long their oldest order has waited, and the
orders behind it, with **Send invoice / Send statement** and **Got paid**, which opens the Payment screen with "Priya paid
1300" filled in. A customer with several unpaid orders gets one statement listing them all instead of one message per order;
one order gets the same invoice as before. Two new routes, `GET /api/mobile/payments-due` (read-only) and
`POST /api/mobile/payments/statement` (changes nothing but the public bill link, so it can be asked again), and
`pendingPayments.top` on `GET /api/mobile/today`. Needs a new APK and a redeploy.

## Stockpot Quick app: Send invoice

A **Send invoice** button is now on the screen after an order is saved and on every card in Upcoming. It asks the server
(`POST /api/mobile/orders/:id/invoice`, read-only apart from making or refreshing the public bill link, as the hand-over does)
for the invoice and opens WhatsApp to the customer when the order has a phone number, or the phone's share sheet when not.
The text is a proper invoice: each item with what it came to, delivery, discount and GST when there are any, the total, then
"Paid in full. Thank you!" or the advance received and the balance due with the business's UPI ID, and the link to the bill
online. A multi-item order is one invoice, a cancelled order has none, and the hand-over's one-line bill is unchanged. Needs a
new APK and a redeploy.

## Stockpot Quick app: voice listens for your own words

When the owner speaks, the phone's recogniser is now told which words to expect: the menu items (as people say them, "Pumpkin
Seed Bread", and as written, "Pumpkin Seed Bread (500g)") and the materials, from the new `GET /api/mobile/speech-phrases`
(read-only, the caller's own business). Customers' names are a separate switch in Settings, Voice, off by default, because
the hints are sent to the speech service with the audio; with it on, full and first names from the last year's orders are
added after the menu. The list is capped at 100, kept for ten minutes on the phone and emptied on sign-out. On Android the
hints take effect from Android 13. Needs a new APK; the server part needs a redeploy.

## Stockpot Quick app: app icon, splash screen and notification icon

The phone app now has Stockpot's own icon (the pot mark in white on the brand teal, with Android's adaptive and themed
layers kept inside the safe area), a splash screen (the dark pot on the canvas colour; there was no splash setting before, so
Android showed a default one) and a proper small notification icon (a white shape; before, the status bar showed the app icon
as a plain square). Made from `logo-full.png` by `mobile/scripts/generate-icons.py`. Needs a new APK.

## Stockpot Quick app: notifications can be set up without editing committed files

`mobile/app.config.js` adds, to what `app.json` says, the Firebase file Android needs for push (`google-services.json`, put in
`mobile/`, ignored by Git) and the Expo project id the push service needs (`EXPO_PUBLIC_EAS_PROJECT_ID` in `.env`). With
neither present the app builds exactly as before, so CI is unaffected. `mobile/README.md` now has the notification setup for
a local build (Firebase file, Expo project, FCM key uploaded to Expo, rebuild, then the server's secret and cron job).

## Stockpot Quick: sizes of the same item (small and large)

When the menu has the same thing in several sizes ("Pumpkin Seed Bread (350g)" and "(500g)"), the phone app no longer lets
the model quietly pick one, and no longer calls "large pumpkin seed bread" an unknown item. The words decide, in code: a
weight that is said ("500gm") picks the one with that weight; "large" or "big" is the heaviest and "small" or "mini" the
lightest when every size has a weight (or the size word is in the names, "Chocolate Cake Large"); "medium" is the middle one
of three; and when the words do not choose, it asks "Which pumpkin seed bread did you mean?" with every size as an option.
The same for something made. The model is also told to leave a size it was not told to the owner. An item that is the only
whole match for what was said ("brownie" when there is also a "Brownie Sundae") is still taken without asking; the web
app's order and production forms are unchanged.

## Stockpot Quick app: speak an entry

The mic now works. On Today it opens the capture screen already listening; on the capture screen the round mic starts and
stops listening. The words appear in the text box as they are heard (English as spoken in India), added after anything
already written, then the owner checks them and taps Read it, so nothing is read or counted unseen. The button turns red with
a stop square while listening, leaving the screen stops the microphone, and a refused microphone, a missing speech service,
no connection or silence are each said in plain words, with typing still available. Uses `expo-speech-recognition` (Android's
recogniser is Google's and sends the audio to Google unless the language is downloaded for offline use, which the privacy
policy should mention), so the APK needs rebuilding. Hindi and biasing the recogniser to the owner's own names come later.

## Stockpot Quick app: sign in with Google

The phone app's sign-in screen has a "Continue with Google" button (Android) that opens the phone's Google account sheet
and signs in to Firebase with it, so it is the same account and kitchen as signing in with that Google account on the
website. It shows only when `EXPO_PUBLIC_GOOGLE_WEB_CLIENT_ID` is set; signing out forgets the chosen Google account on the
phone. Cancelling the sheet is not an error, and the failures that can happen (Play services missing, an account that
already uses a password, the app's signing key not registered with Google) are said in plain words. Uses the
`@react-native-google-signin/google-signin` library, so the APK needs rebuilding; the one-time setup (Web client ID, then
the Android app's SHA-1 in Firebase) is in `mobile/README.md`.

## Stockpot Quick: a faster, explainable reading, and a note on building the APK

Reading a message on the phone no longer waits for the plan check and the owner's data one after the other, and the data
itself is read in parallel where it does not depend on anything else. The server logs one line per reading,
`[quick] parse`, with the kind, how many model calls it made (a second one means the first failed the check) and how many
milliseconds went on the plan check, the data, the daily count, the model and building the draft, with nothing the owner
wrote, so a slow reading can be explained from the logs. While reading, the capture screen now says "Reading what you
wrote...", then "Checking the numbers...", then "Still working, nearly there..." instead of a bare spinner. `mobile/.gitignore`
now ignores the generated `android` and `ios` folders, and `mobile/README.md` has the steps (and the problems met) for
building an APK on a Windows computer.

## Fix: a price per kilo on a quantity in grams (stock bought, phone app)

"500gm khapli flour at Rs.185/kg" was priced as 500 x 185 = 92,500 for the line, so the flour's cost came out at
Rs.1,68,195 a kg. A price written per unit ("185/kg", "400 a kg", "0.18 per ml") is now read against the unit written
beside it, by the code and not the model: the quantity is put into that unit first (500 g is 0.5 kg, so 92.50), and a
price with no unit beside it is not used, the total is asked instead. A rate the model puts in the total field is
treated as a rate. Also across the app: `convertAmount` now divides for small-to-big conversions (9 g is exactly
0.009 kg, no 0.009000000000000001) and ignores case in unit names; a restock plan refuses a unit that does not convert
to the material's (it used to pass the quantity through unchanged). The conversion table itself (g, kg, ml, l, with
1 g = 1 ml) was checked pair by pair and is correct.

## Stockpot Quick app: notification settings and push

The phone app's Settings screen now has the notification choices (morning summary and its time, running low, use by
soon, due tomorrow and its time) and a "Turn on notifications" button that asks for permission and registers the phone.
The phone is switched off for an owner when they sign out, so a shared phone only buzzes for whoever is signed in, and
tapping a notification opens the screen it is about. Server: `DELETE /api/mobile/push-token` switches a phone off.
Trying it on a real phone needs a development build, an EAS project id and (Android) FCM credentials; see
`mobile/README.md`.

## Stockpot Quick app: Upcoming and hand over

The phone app's Upcoming tab lists open pre-orders by day, overdue ones first, with what is paid and what is left,
and a warning when there is not enough finished stock. Hand over opens a sheet to record the hand-over and, if the owner
chooses, the balance received (UPI, cash, card or other), then offers to share the bill on WhatsApp. Send confirmation
opens WhatsApp to the customer with the usual confirmation text (the server writes the texts, so they match the web app).

## Stockpot Quick app: telling it what happened, and confirming (typed)

In the phone app, the Today mic and the four shortcuts open a capture screen: type what happened, tap Read it, answer
what is unclear one question at a time, check the draft with the figures the server worked out (an order, stock bought,
something made with a "produce anyway" warning if an ingredient would run short, or a payment), and save. A saved
summary follows. An unsaved entry is kept on the phone and offered again; saving needs a connection and is safe to
retry. Speaking it arrives with the next update. Amounts now read as `₹2,350` and `₹1,00,000` (no ".00" when whole, lakh
grouping) in the phone's status lines and previews. Fixed: the order save reported the whole total as still owed for an
order paid in full.

## Stockpot Quick: the phone app begins (`mobile/`)

A new Expo (React Native) app, for Android now and iOS later: sign in with email and password, a "Try the demo
kitchen" button (the server fills a demo account with the sample kitchen; only demo accounts, only once), and the
Today screen with what needs attention, "All clear", the mic and the four shortcuts, as designed. Capturing what
happened, the confirm screens, Upcoming and notification settings follow. CI now type-checks the app and
bundles it for Android.

## Stockpot Quick: the notifications job (server)

A scheduled job sends the phone app's notifications through Expo: a morning summary at the owner's chosen time
(orders due, payments pending, running low, use by soon), a running-low notice when a material newly drops below
its alert level, a use-by notice for materials and finished batches within two days of their date, and an optional
evening reminder of tomorrow's pre-orders. It respects each owner's switches and time zone, sends at most one of
each kind per day, never at night for stock and use-by, and says nothing when there is nothing to say. Two runs
overlapping cannot send the same thing twice; a notification no phone accepted is retried on the next run; a phone
that has uninstalled the app is switched off. It is triggered by calling `POST /api/internal/notifications/run`
with a shared secret every 15 minutes (a Render Cron Job; setup in the README) and is off until
`NOTIFICATIONS_CRON_SECRET` is set. Not yet used by any screen.

## Stockpot Quick: reading an order from what the owner said (server)

`POST /api/mobile/parse` reads a typed or spoken order into a draft the phone app can confirm, and the
questions the message leaves open (which menu item, the date, whether it was paid, how an advance was paid,
a pre-order when there is not the stock). It uses the web's own order reader and checks, removes phone
numbers and known customers' names before the model sees the message, shows the figures the save will use,
and saves nothing. Answering a question does not use the model again. Not yet used by any screen.

## Stockpot Quick: reading stock bought, something made and a payment (server)

`POST /api/mobile/parse` now also reads "bought 5 kg butter for 2000", "made 40 croissants yesterday, 3
burnt" and "Priya paid 900 by UPI". Every number, unit and name the model gives must be written in the
message; an unknown material or menu item is flagged, never created; a missing price, unit, date, customer
or method is a question. A payment must settle whole orders, oldest first, as the save requires, and the
amounts that would work are offered. Previews show the new stock and cost per kg, the cost of the run and
any ingredient it would run out of, and what is left owing. Voice reading has its own limit of 60 a day
(`AI_QUICK_DAILY_LIMIT`), separate from the web's order-message limit.

## Fix: ingredient and item stock when several items are logged or deleted together

When one "Log Production Run" had two items that use the same ingredient (say flour in both a
croissant and a sourdough), only the last item's use of that ingredient was taken off. Flour at
1,000 g with 200 g and 100 g used came out at 900 g instead of 700 g. The same happened to the
finished stock of an item entered twice in one session, to an ingredient listed twice in one
recipe, and in reverse when a whole session was deleted (too little was given back).

Each step now starts from the stock the previous one left, and an ingredient used more than once
is deducted by the total. Only the stock figure is written, not a copy of the whole ingredient, so
an older cost can no longer be put back by mistake.

**Worth checking:** sessions logged before this fix with a shared ingredient took off too little of
it, so those ingredients' stock may read higher than what is on the shelf. A stock count, then a
correction in Inventory, puts them right.

## The paywall is now switched on from the server

The paywall used to be bypassed by a constant in `src/App.tsx`, so a new sign-up went straight into
the app and never saw checkout. It is now decided by the server, per account, and stays off for
everyone until you set it:

- `BILLING_ENFORCED_EMAILS=you@example.com` puts only those (verified) accounts behind it, so the
  whole trial and payment flow can be tried on the live site with Razorpay Test Mode while everyone
  else is unaffected.
- `BILLING_ENFORCED=true` puts every account behind it, for launch.
- Never applied to demo accounts, while `BILLING_DISABLED=true`, or when the Razorpay settings are
  missing (so nobody is locked out of an app they cannot pay for).
- An account behind the paywall sees "Start your free trial" after signing in, which opens
  Razorpay Checkout; Settings → User Account also offers Start free trial for any account
  without a plan.

## Landing page headline

The hero headline is now "The CFO of your food business", with "Know exactly how much money your
food business makes." directly under it (this replaces the old headline wording, "Know exactly
what your food business makes."). The same wording runs through the page: the problem section
now asks "Busy every day. Still not sure how much money you made?", the third feature reads
"Know how much money every order made", and the closing banner says "Know exactly how much
money you made this week."

## Payments move from Stripe to Razorpay, and the free trial is 45 days

Subscriptions now use Razorpay Subscriptions. Checkout opens in a Razorpay popup over the app
(the customer no longer leaves it); when they pay, the app sends Razorpay's signed proof to the
server, which checks it and reads the real state of the subscription from Razorpay, and a
webhook keeps it right afterwards (renewals, failed charges, cancellations).

- **Free trial: 45 days** (was 14), set in one place (`src/utils/trial.ts`) for the landing
  page, paywall, Terms and the server. The customer approves a payment mandate to start, and the
  first charge is taken when the trial ends. Cancelling and re-subscribing never gives a second
  trial.
- **Cancel in Settings.** The Stripe billing portal is gone; Settings shows the plan (free trial,
  active, payment needed, cancelled), when it renews or ends, and a Cancel subscription button
  that asks first. A paid plan ends at the end of the period already paid for; a trial ends at
  once and is never charged. Someone without a plan can start or restart one there.
- **Safer by design.** A payment is only believed after its signature checks out against the
  account's own subscription; webhooks are signature-checked on the raw body, ignore a replaced
  checkout, and ignore an event older than one already applied.
- **Needs Razorpay set up before it can be used:** `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`,
  `RAZORPAY_PLAN_ID` and `RAZORPAY_WEBHOOK_SECRET` (see `.env.example` and the README). The
  paywall is still switched off, as before. Only tested against mocks so far: it needs a run in
  Razorpay's Test Mode, including whether a first charge 45 days ahead is accepted.
- The `stripe` package and `lib/stripe.ts` are removed. Terms and Privacy now name Razorpay.

## Landing page hero

The top of the home page now follows the updated design: a "STOCKPOT / Kitchen Intelligence"
header with Sign In / Demo, the headline and trial terms, a full-width bakery-counter photo
with the tablet on it, the "Made ₹743.04 on this order" callout and a "Stockpot Demo Kitchen"
badge, and a row of four quick facts (Per-dish, UPI + QR, Auto-fill, Live Alerts).

- The callout keeps the real order it came from (Butter Croissant × 8, demo kitchen) instead
  of an invented "Order #1042".
- The hero photo is `public/landing/hero-kitchen.webp` (1376 × 768); swap in a larger copy
  if you have one.
- The old tablet-frame Dashboard capture was removed from the hero and from `public/landing/`.

## New landing page

The home page is rebuilt from the new Stitch design, using the copy from the website content
plan. Hero with the real Dashboard on a tablet, the three profit leaks, four feature blocks
(orders from a message, bills and UPI, true profit per order, price alerts), the morning
briefing and stock cards, a four-step "how it works", the ₹1,200 a month plan with the
14-day trial, and ten FAQs.

- Screens shown are real captures of the app on the demo kitchen. Old screenshots and the
  two banner images that nothing uses any more were removed from `public/landing/`.
- No claim is made about GST on the price (undecided), and design claims the app does not
  back up (supplier-invoice alerts, baking-loss tracking, brand names) were left out.
- Nav links scroll to Features, How it works, Pricing and FAQ; the extra web-font load was
  dropped, the page uses the app's own fonts.

## Fixes

- **Target margin, alert threshold and price rounding now stay set.** They were saved but not
  read back when the app loaded, so they went back to the defaults after a reload.
- **Advance amount on a phone.** In Add Order's pre-order form the amount box was squeezed
  to nothing and the payment-method list ran off the screen; the amount now has the room.
- A margin alert no longer offers the same price twice (back to the old margin and your target
  can come to the same price).

## Log a production run from a note

In the Log Production Run form, type or paste what you made ("Made 40 croissants and 24
muffins this morning, 3 croissants burnt") and press **Fill the form**. The items,
quantities, date and notes are filled in for you to check; nothing is logged until you
press Log Run.

- It only fills in what you wrote. A quantity you did not write is never assumed, an item
  that is not on your menu is shown as "Couldn't find 'croisant'" with the closest menu
  item to choose, and a time it cannot place ("tomorrow") leaves the date for you to set.
- Waste you mention is turned into the sellable yield for a single item (made minus
  waste, worked out by the app). With several items it tells you which waste to record
  with Discard in the Production Log.
- Shown only when AI is on for your account (not in the demo); phone numbers are not
  sent. It uses one of your daily "read a message" requests.

## Pricing in the AI

The briefing and "Ask your business" now know about prices.

- **Briefing.** If a menu item's margin has slipped, the briefing says so ("Butter Cake
  margin is down from 83% to 70%, with Butter up +67%. A price of ₹450 would restore it"),
  and flags an ingredient that has got dearer over the last month.
- **Ask your business** can answer "which prices should I raise?" and "which ingredients
  are getting expensive?" from the same numbers, and "what if I raise prices by 8%?":
  the app works the sum out from your own sales and the AI explains it, including how far
  sales could fall before you are no better off. Under that answer it prints what it
  assumed (which items, how much, how many days of sales) so you can check it. Every figure
  still comes from your data; the AI only writes the words, and a number it writes
  that you did not is refused. A what-if uses two of your daily questions.

## Price & margin intelligence

Stockpot now watches your margins and tells you when a price needs to move. All of it is
arithmetic over your own purchases, orders and recipes (no AI), and it works on the pre-GST
price like every other figure.

- **Margin drift.** Each menu item remembers the day its price was set and what it cost then
  (per ingredient). When ingredient prices rise, the item shows "Margin 68% → 57% · Butter
  +14%", and expands to the ingredients that moved, what each added to the unit cost, and a
  one-tap "Use ₹X" that puts the margin back (and starts a new baseline). A recipe edit is
  shown as its own line ("Recipe changes +₹X, not ingredient prices"), never blamed on an
  ingredient. Items priced before this shipped show "Tracking margin since <date>" and are
  measured from that day; nothing is reconstructed.
- **Target margin.** Set one in Settings (Pricing) and optionally per item. Suggested
  prices are now cost ÷ (1 − target), plus GST when prices include it, rounded up to the
  nearest ₹5 (changeable). Until you set a target, suggestions are the old 3.5× markup and
  nothing is flagged as under target.
- **Needs repricing.** A Menu filter and a Dashboard card ("2 items need repricing") for
  items whose margin slipped 5 points (changeable) since pricing, or is under their target.
- **What if…** On the Menu: change prices by a % or enter exact prices, go by the last 30
  or 90 days of real sales, optionally guess a sales change, and see monthly contribution
  now and after plus the honest answer: "You could lose up to 12% of these sales and still
  make the same profit as today." Fixed costs do not move with price, so this is also the
  change in profit. Items with no recent sales say so rather than showing 0%.
- **Ingredient price stats** in each material's price history: last price paid, 90-day
  average, 30- and 90-day change ("not enough history yet" until there is a purchase old
  enough to compare with), and which recipes use it with the cost of a 10% rise.
- **The sale price saves when you finish typing** (leave the field or press Enter) rather
  than on every keystroke, so one price is one write and one baseline.
- **Margins on GST-inclusive menus are now worked out on the pre-GST price** on the Menu
  screen (they were on the GST-inclusive price, which overstated them).

## Pre-orders

Take an order for a later day. In **Add Order**, switch from *From stock* to *Pre-order*,
pick the due date (and a time of day if you like), add notes, and optionally an advance.

- **No stock is taken when you book.** The units leave `finishedGoodsStock` when you hand
  the order over, all items of a multi-item order together or none. Booking works even
  when the shelf is empty.
- **Revenue lands on the due date.** Every actual figure (profit, revenue, Dashboard,
  Orders stats, Pending Payments, customers, AI figures) counts only orders dated today
  or earlier in your time zone and not cancelled. Orders booked for later are shown
  separately as **Booked for later ₹X**, with the advances you hold.
- **Advances.** An advance can be UPI, cash, card or other. The bill shows the advance and
  the balance, the UPI QR asks for the balance, and Pending Payments owes the total less
  the advance. Payment fees are charged on the advance at the rate in force the day it
  was taken and on the balance at the order's own rate.
- **Handover** asks you to collect the balance, re-costs the order at today's material
  prices (the price and item name stay as booked) and takes the stock.
- **Cancel** a pre-order and either refund the advance or keep it. A kept advance is
  income on the day of cancellation (it is in profit and True Profit, with its own
  driver), and the cancelled order is never counted as a sale.
- **Orders tab.** New *Upcoming* (due after today, grouped by day, handed over early
  included) and *Cancelled* filters, and a pre-order tag with due date, advance, balance
  and notes on each row. **Dashboard:** a "Pre-orders due" card for today and tomorrow
  with *View in Orders*.
- **Per-line price.** Each item in an order can carry its own price (a custom cake, a
  wedding quote); the menu price is only the default.
- **Booking confirmation** with a ready WhatsApp message (date, time, advance, balance).
- **AI.** The daily briefing leads with pre-orders due today and tomorrow, the chat and
  snapshot know about them, and the order message reader switches a future date to
  Pre-order and fills the notes and advance. Customer stats ignore not-yet-due pre-orders.

## Customer suggestions in Add Order

Type the first letters of a returning customer's name, or three or more digits of their
phone number, and Add Order lists matching past customers. Picking one fills both the
name and the phone, so a repeat order takes two taps.

- Each suggestion shows the name, the phone ("no phone" if there is none), when they last
  ordered and what they usually order, so two people called Priya can be told apart.
- A name matches the start of the full name or the start of any word ("pri" and "sha"
  both find "Priya Sharma"); case and accents are ignored. A phone number matches
  anywhere in the last ten digits, ignoring spaces, +91 and a leading 0.
- Nothing is chosen for you: the list opens only when you type, Enter picks only a row
  you moved to with the arrow keys (and never submits the form), Esc closes it, and a
  new name stays a new customer. Fully usable with the keyboard, a mouse or a finger.
- The same customer grouping as the Customers panel and Pending Payments, so one Priya
  there is one Priya here.

## Reorder suggestions

A **Reorder suggestions** card on the Inventory tab shows which materials will run out
before the low-stock alert would warn, when, and how much to order
(`docs/AI_CFO_DESIGN.md`). It is a calculation from your own production runs and
discards over the last four weeks (the larger of the 28-day and the 7-day rate, so a
busy week counts), with no AI, so every account sees it.

- A material is shown when it has about four days of stock left (two days to get it plus
  two spare). The suggested quantity covers the next week on top of that, rounded up.
- "Already low" marks one the low-stock alert already covers; "Low confidence" marks one
  with under two weeks of history or very uneven use.
- A material used for under a week is not guessed at: the card says there is not enough
  history yet. Restocks and R&D are not counted as use.
- The briefing and the chat know about it too, with the numbers filled in by the app.

## Add an order from a pasted message

The Add Order form can fill itself from a customer's WhatsApp message
(`docs/AI_CFO_DESIGN.md`). Paste the message, press "Fill the form", and the items,
quantities, customer, date, payment, discount and delivery address are filled in for
you to check. Nothing is saved until you press Add Order, and stock is still checked.

- It only uses what the message says: quantities, names, the date phrase, the address
  and discounts must all be written in the message, or the reading is rejected and you
  fill the form by hand. The date is worked out by the app ("Saturday", "12 Oct",
  "12/10"), and a percentage discount is turned into an amount from the order's value.
- Items that are not on your menu are listed ("Couldn't find 'croisant'"), with the
  closest menu item to pick if you want it. Nothing is added for you.
- Phone numbers and the names of your existing customers are not sent: a known
  customer is recognised on your device and filled in from their own record. The name
  of a new customer and the delivery address, if in the message, are read by the AI.
- New: an optional **delivery address** on the Add Order form.
- 30 messages a day per account (`AI_PARSE_DAILY_LIMIT`). Not shown in the demo or to
  accounts without AI.

## Fix: settings could be reset to the defaults

The Settings screen autosaves a second after `settings` changes. Before the stored
settings had been read (a slow connection, a read that failed, a new sign-in)
`settings` was only the built-in defaults, so the autosave could write those over
the stored values, blanking the business name, phone number, UPI id, address, email,
GST settings, fixed costs, payment fee rates and time zone (categories and currency
are saved separately and were not affected). Now nothing is saved until the stored
settings have loaded, and then only what differs from what was loaded; the Save
button does nothing before then; and a new sign-in starts again from "not loaded".
Existing settings that were already overwritten have to be entered again.

## Fix: AI calls with an API key that is not tied to a workspace

Anthropic rejected every AI call from a key that was not created inside a
workspace ("This API key is not scoped to a workspace"), so the briefing fell
back to its built-in summary and the chat said the AI service could not answer.
The server now sends the `anthropic-workspace-id` header when the optional
`ANTHROPIC_WORKSPACE_ID` environment variable is set. A key created inside a
workspace needs nothing.

## Ask Your Business

A chat for questions about your own business (`docs/AI_CFO_DESIGN.md`), opened
from a floating "Ask" button.

- Ask about this month so far, last month, the last 7 days or the last 30 days:
  why profit moved, what to stop selling, which customers to get back in touch
  with, where money is being lost. Customers can be named in the question.
- The answer is words only: every number in it is filled in by the app from your
  own figures after the server has checked it, so the AI cannot invent one. If an
  answer fails the check twice, nothing is shown and the question still counts.
- Customer names are replaced by labels on your device before a question is sent,
  and phone numbers are removed, so the AI service never sees either.
- 30 questions a day per account (`AI_CHAT_DAILY_LIMIT` on the server). Not shown
  in the demo or to accounts without AI. Price-change advice and "what if I raise
  prices" arrive with the pricing work; the chat says so until then.

## Fix: sold stock no longer shows as "in stock" on production batches

Adding an order took the units off the item's stock count, but each production
batch kept its own "N left", so the Production tab ("In stock · N left"), the
Freshness alerts and the oldest-batch and aging badges still showed units that
were already on an order. Batches now show what is really left: the shelf count
is spread over the batches, newest first, so the oldest units are the ones sold
(`utils/batchStock.ts`, applied once in `App.tsx`). Editing or deleting an order,
discarding stock and wastage are all reflected too. Nothing is written back, so
existing data is corrected as soon as the app loads.

## Daily briefing

"Yesterday's briefing" at the top of the Dashboard (`docs/AI_CFO_DESIGN.md`).

- The headline, tiles and 7-day bars are the app's own numbers. The AI writes
  only the explanation and a short attention list, as words and tokens that are
  validated on the server (retried once, then replaced by a summary built by code)
  and resolved in the browser against the app's figures. No number comes from
  the model.
- One briefing per day is cached per account; a refresh button regenerates it
  within the daily allowance. Demo accounts see a clearly labelled sample built
  from the demo data. Accounts without AI see no card.
- The card waits until every collection has loaded (new `dataReady` flag), so a
  half-loaded app never produces an empty briefing.
- When yesterday's comparison day was a loss or zero, profit is described as
  "up/down ₹X" rather than a percentage.
- Still switched off unless `AI_FEATURES_ENABLED=true` with a key (use
  `AI_ALLOWED_EMAILS` during the trial).

## AI plumbing (switched off; no AI feature yet)

Shared groundwork for the AI CFO (`docs/AI_CFO_DESIGN.md`). Nothing user-facing
and no model call yet, and it does nothing unless `AI_FEATURES_ENABLED=true`.

- **The server decides who may use AI.** Until now billing was enforced only by
  the browser, and the demo is an open sign-up, so any account could have called
  a paid API. Now every AI route passes `requireAiAccess`: AI must be switched on
  with a key; demo accounts are always refused; an optional allow-list
  (`AI_ALLOWED_EMAILS` / `AI_ALLOWED_UIDS`) limits it to named accounts during the
  trial whatever their billing; otherwise an account needs an active or trialing
  subscription (or the server must be in trial mode). It fails closed.
- **Daily caps, configurable on the server.** Per user per feature (chat 30,
  briefing 4, order parsing 30) and a global daily ceiling (1500 calls), counted
  atomically in Firestore before any model call. A user's day follows their time
  zone. `GET /api/ai/status` reports what is available and what is left.
- **No model-generated figures** (`src/utils/aiFigures.ts`, `aiSnapshot.ts`). The
  model will only be able to write words and tokens like `{{fig:profit_change}}`;
  the app computes every number (including changes and percentages) and renders
  tokens itself. A guard rejects any answer with a digit, a spelled-out number or
  an unknown token outside a token, so an invented figure cannot reach the screen.
  The snapshot sent to the model holds customers as short labels only: no names
  and no phone numbers (tested).
- **Rules.** `users/{uid}/briefings` is owner-read, server-write; the usage
  counters cannot be read or changed by any client. 5 new rules tests (37 in all).
- Adds `@anthropic-ai/sdk`. Server settings: `AI_FEATURES_ENABLED`,
  `ANTHROPIC_API_KEY`, the allow-lists and `AI_*_DAILY_LIMIT` (all in the design doc).

## Customer insights and a business time zone

First part of the AI CFO work (design in `docs/AI_CFO_DESIGN.md`). This part
makes no AI call and works with AI features off.

- **Customers panel in Orders.** Shows who has ordered, across all dates:
  customers who are **due** for a reorder, **lapsed**, or all, each with last
  order and how long ago, their usual gap between orders, favourite items, what
  the business made on them (from `profit.ts`, so it matches the Orders tab) and
  a **WhatsApp** button that opens their chat with a short message ready
  ("Hi Priya, shall I keep Chocolate Cake for you this week?"). Nothing is sent
  until you press send in WhatsApp. A customer is the same person whether the
  phone is typed `+91 98450 10101` or `9845010101`; customers with no phone are
  known by name and marked "No phone".
- **How due and lapsed are decided** (`src/utils/customers.ts`): the usual gap is
  the median days between order dates once there are three of them. Active until
  that gap has passed since the last order, due up to twice the gap, lapsed
  after. Floors stop a near-daily customer being flagged on a quiet day, and the
  plain 30-day rule applies only to customers with fewer than three orders, so
  someone who orders every 40 days is not called lapsed at day 31.
- **Business time zone** (Settings, Business): "today" for the Customers panel is
  the date in your time zone, default India. Until now dates came from UTC, so an
  Indian shop was a day behind from midnight to 5:30am. Only the new features use
  it so far; the rest of the app is unchanged.
- **Demo.** Hotel Sai Residency orders every other day, so the panel shows a
  customer who is due.

## Fix: restocking in grams, and GST shown when GST is off

- **Quantity in another unit.** The restock form only took the item's own unit,
  so "500" for an item kept in kg added 500 kg, and the price paid for 500 g
  was treated as the price for 500 kg. The quantity now has a unit picker next
  to it (g or kg, ml or l; items counted in pcs have none), starting on the
  item's own unit. What is typed is converted to the item's unit, and the price
  paid is for that whole quantity, so 520 for 500 g adds 0.5 kg at 1,040 a kg.
  The form says so as you type ("Adds 0.5 kg to stock", "Cost per unit: 1,040.00
  / kg", "For the whole quantity above, 500 g"). Weight and volume are not mixed.
  The price log entry records the converted quantity and the price per item
  unit.
- **GST only when GST is on.** The form always showed "GST (5%)" and a "Total
  paid" that included it, using a made-up 5% for any item without a rate. It
  was display only (stock and cost were never changed by it), but it looked as
  if tax was being added. With GST off, nothing about GST appears and the price
  box is just "Total price paid". With GST on, the GST and total show for items
  that have a GST rate; an item without one says so instead of assuming a rate,
  and the price box reads "before GST".
- Cancelling a restock now clears what was typed, so the next restock does not
  open with the previous item's numbers.

## Security: Firestore rules rewritten (needs deploying)

**Any signed-in user could grant themselves free access and read other
customers' data.** The deny rules in `firestore.rules` for the user document
and `integrationCredentials` did nothing. Firestore rules are additive: when
several `match` blocks cover a document, access is granted if *any* of them
allows it, so a specific `allow ... if false` never overrides a broader
`allow`. The catch-all `match /{document=**}` under `/users/{userId}` also
matches the user document itself (a recursive wildcard matches zero segments),
so the owner could write it. Confirmed against the Firestore emulator: an
ordinary user could

- write `role: 'admin'` on their own user document, and then read and write
  **every other user's data** (the admin check reads that `role`);
- write their own `billing` field (subscription status), bypassing payment;
- read, overwrite and delete their stored Shopify and Odoo tokens;
- edit and delete ingredient price log entries.

The file no longer uses a recursive wildcard. Each collection the apps use
(`materials`, `menu`, `orders`, `experiments`, `productionRuns`, `wastageLogs`,
`settings`) is listed; `priceLog` is create-and-read only; the user document is
read-only for everyone; and everything not listed (other subcollections, deeper
nesting, `integrationCredentials`, `bills`) is denied by omission, which another
rule cannot undo. Admin access (by `role` or the verified owner address) is
unchanged for business data. The server uses the Admin SDK and is unaffected.

- **Tests.** `npm run test:rules` runs 32 tests against the Firestore emulator
  (`test/rules/firestore.rules.test.ts`), and a `firestore-rules` job runs them
  in CI. The same tests fail 10 ways against the old rules. Needs Java 21.
- **Adding a collection.** A new client-side collection under `users/{uid}` must
  be added to `isBusinessCollection` in `firestore.rules` (and to the test), or
  the app will be denied. This is deliberate: it fails closed.
- **Deploying.** Changing the file does not change production. Publish it with
  `npx firebase-tools deploy --only firestore:rules --project stockpot-adffe`
  (a `firebase.json` is now in the repo), or paste it into the Firebase console
  under Firestore, Rules. Until it is deployed the old, open rules are live.
- **Still worth doing.** Check whether any user document already has a `role` or
  a `billing` value nobody put there, and whether any account is a stranger's.
  Rotating Shopify and Odoo tokens is only needed if you suspect abuse.
- Also fixed: an ESLint error (a ref assigned during render) in the inventory
  hook added by the price log, which would have failed CI's ESLint step.

## True profit, part 3: ingredient price log and per-product profit

The last of the three True Profit steps.

- **Ingredient price log.** Every price paid for a material is now recorded in
  a new `users/{uid}/priceLog` collection, from today on (nothing is
  back-filled, so history only accumulates from this release). An entry holds
  the material, date, price per unit excluding GST, the unit it is in, how much
  was bought and the material's moving-average cost afterwards, plus why it was
  recorded: **Restock** (written in the same batch as the stock and cost update,
  so a restock is never half recorded), **Opening cost** (a material added with a
  cost, one at a time or from CSV) and **Edited by hand** (the cost box in
  Inventory). Entries are only ever added: editing or deleting a material never
  changes or removes its history.
- **Hand edits are logged once.** The cost box saves on every keystroke, so
  typing `0.045` would otherwise log 0, 0.0, 0.04 and 0.045. A hand edit is
  logged once the box has been quiet for a second, as where the edit ended, and
  not at all if it ended where it began or was cleared. It lives in the
  inventory hook, not the screen, so it still lands if you switch tabs straight
  after typing.
- **Changing a unit doesn't corrupt history.** Each entry keeps the unit it was
  recorded in, and the history shows it in the material's current unit when the
  two convert (45 per kg shows as 0.045 per g after switching to grams).
- **Price history in Inventory.** A history button on each material opens its
  recorded prices, newest first: date, price per unit, how much was bought, the
  average after, and why. Read-only, with no charts or alerts yet; Price &
  Margin Intelligence will build on the log.
- **Per-product profit in Menu.** Each menu item shows units sold, revenue, what
  it made and what that is per unit over a chosen period (last 7, 30 or 90
  days, or all time; default 30), next to its recipe margin. When a product's
  recipe margin is healthy but it keeps a lot less of its sales once discounts,
  payment fees and delivery are taken off, it says so. Figures come from the
  same sums as the Orders and Summary screens (`productProfits` in
  `src/utils/profit.ts`): a product's own sales, ingredients and packaging are
  exact, and what an order shares between its items (delivery charged,
  discount, courier fee, payment fee) is split by each item's share of the
  order's sales, so the products always add up to what the orders made.
- **Demo.** The demo bakery has a price history for every material; butter,
  eggs, chocolate chips and yeast were topped up at a different price, and the
  history is worked out so the average ends at each material's current cost.
- **Known limits.** At the time, append-only was only a rule of the app code,
  because the old rules' wildcard allowed every write (see "Firestore rules
  rewritten" above, which now enforces it). Dates use UTC, like the rest of the
  app.

## True profit, part 2: discounts, payment fees, fixed costs and "Made"

The second of three steps. Orders now show what they actually made, and the
dashboard shows a True Profit that includes the costs that aren't tied to any
one order.

- **Made on every order.** The Orders tab shows "Made ₹743" under each order
  (and once for a multi-item order, in its header), coloured by the same margin
  bands as menu items. Click it for the sums: items, delivery charged, discount,
  ingredients, packaging, courier fee, payment fee, then what was made. A loss
  reads "Lost". Orders from before prices were recorded are marked "est.".
- **Discounts.** Add Order has an optional discount off the whole order, and
  it can be edited later from the order's details. It is stored once per order
  (on the first item), comes off income and profit once however many items the
  order has, shows as a Discount line on the bill and the public bill page, and
  GST is worked out on the discounted amount. It can't exceed the order total.
- **Payment method and fees.** "Paid by" (UPI, cash, card, other) on Add Order
  and in an order's details. Settings has a fee percentage per method. The rate
  is stamped on the order when the method is recorded (`paymentMethod`,
  `paymentFeeRate`), so changing a rate later never rewrites past profit. The
  fee is a percentage of what the customer paid and only counts once the order
  is paid. Marking a pay-later order paid, singly or as a customer's whole
  pending list, now asks how it was paid.
- **Fixed monthly costs.** Rent, gas, salaries and the like, in Settings, each
  with an optional From and Until date. They are spread evenly over the days of
  each month and counted for whatever period the dashboard shows, so a cost that
  stops or changes keeps the right history if you end it and add a new line.
- **Dashboard.** New cards: True Profit (contribution minus wastage, payment
  fees and fixed costs), Average Order Contribution, and Fixed Costs, Payment
  Fees and Discounts when there are any. Net Profit keeps its old meaning
  (before fees and fixed costs). Unpaid orders count as income, with an
  "Includes ₹x not yet paid" note.
- **One set of sums.** `saleAmounts` in `src/utils/profit.ts` is shared by the
  bill, the Orders tab and the dashboard, so a bill's total is exactly the
  amount the payment fee is worked out on.
- **Demo.** The demo bakery has UPI, cash and card payments (card 2%), one
  discounted café order and three fixed costs, so every new figure shows.

## True profit, part 1: stable history and one place for the maths

Profit now means what the business actually made, and past figures no longer
move when prices change. (This is the first of three steps; discounts, payment
fees and fixed costs, then the ingredient price log and per-product view, come
next.)

- **Past orders keep the price and cost they had.** Every new order is stamped
  with the unit price, the ingredient and packaging cost, the input GST inside
  those costs and the item's name at that moment (`unitPriceAtSale`,
  `unitIngredientCostAtSale`, `unitPackagingCostAtSale`, `unitInputGstAtSale`,
  `itemNameAtSale`; helpers in `src/utils/orderPricing.ts`). Revenue, costs,
  the Orders tab, bills and statements all read the stamp. Before this, raising
  a cake from 600 to 700 added 100 to last month's revenue for every cake sold,
  and restocking butter dearer raised last month's ingredient cost. Tested: with
  prices tripled and costs doubled, the dashboard's profit is unchanged.
  A bill regenerated later no longer reprices either, and a bill for a deleted
  menu item still shows its name and price.
- **Where stamps are written:** Add Order (single and multi-item), changing an
  order's item (re-stamped from the new item; changing only the quantity keeps
  the stamp), Shopify and Odoo imports (at the price the customer actually paid
  when the import has one, otherwise the menu price), and the demo data.
- **Older orders are not back-filled.** That would freeze today's prices into
  old orders. They are valued at today's menu and costs as before, and the
  dashboard says "Includes orders valued at today's prices (est.)" while any
  are in the period.
- **GST-inclusive profit was overstated, now fixed.** In inclusive pricing the
  price already contains GST, which is owed to the government, but income
  counted all of it. Income is now the pre-GST base in both modes (labelled
  "Income (excl. GST)" when GST is on), so **in a GST-inclusive business, income
  and net profit drop by exactly the GST collected**. Checked on the demo with
  5% inclusive: 16,200.00 gross became 15,428.57 income plus 771.43 GST, and
  profit fell by the same 771.43. Exclusive mode and businesses with GST off
  see no change. An inclusive and an exclusive business selling the same base
  amount now report the same profit (tested). The Orders tab's "Revenue
  booked" still shows what customers are billed.
- **One calculation, many readers.** `src/utils/profit.ts` now holds the
  income, cost and profit maths (`financialsForRange`, `orderContribution`);
  `getFinancialsForRange` in `App.tsx` is a thin wrapper, so the dashboard,
  chart and Summary read the same code. It also returns `totalContribution`,
  `avgOrderContribution`, `orderCount`, `packagingExpenses` and `estimated`
  for the screens to come. All existing keys keep their meaning. Wastage is
  subtracted once at business level and R&D stays out of profit, as before; a
  multi-item order's delivery charge and courier fee still count once.
- **Restocking no longer rounds the cost to 2 decimals.** The moving-average
  cost was stored with `toFixed(2)`, so a per-gram cost of 0.045 became 0.04
  (11% low) and 0.0475 became 0.05, distorting every recipe cost. It now keeps
  six decimals.

## Share Menu: a menu PDF sent over WhatsApp

A **Share Menu** button (fork-and-knife icon) now sits next to the bill icon on
each order, and in the header of a multi-item order. It opens a preview of the
current menu as a designed PDF with **Download** and **Send via WhatsApp**,
addressed to that order's customer. It works like the bill: on phones the share
sheet opens with the PDF attached; on desktop the PDF is saved and `wa.me`
opens with a short message ("Hi Priya, here's our menu from Asha Bakes.") to
attach it to. With no usable phone number WhatsApp is turned off with an
explanation, and Download still works. PDF only: no public menu page or QR.

- **The PDF** is drawn from the live menu each time (nothing is cached), on A4
  pages in the same look as the bill: business name, address, phone and logo,
  then each item's name and price under category headings. Only items with a
  name and a sale price are listed. A long menu runs over as many pages as it
  needs, with the section heading repeated as "(continued)" and page numbers;
  a heading is never left alone at the bottom of a page. A 29-item menu in five
  categories made three clean pages. The file is named `<business-name>-menu.pdf`.
- **Two optional fields on a menu item**, set in Menu & Master Recipes under
  each item: **Menu category** (suggests categories already in use) and **Menu
  description** (one line under the name). Items without them show just a name
  and price, under a single "Menu" heading when nothing is categorised.
- **How it is built:** `MenuCard` draws the pages with inline hex colours only
  (no Tailwind classes, so `html2canvas` can read them; a test fails if a class
  ever appears) and explicit pixel sizes on the logo. `src/utils/pdfExport.ts`
  turns rendered pages into a PDF with `html2canvas` and `jsPDF` (loaded only
  when first used) and is generic, so other reports can reuse it.
  `src/utils/menuShare.ts` holds the grouping, pagination, file name and
  message. `src/utils/shareFile.ts` is the save-or-share-sheet step, now shared
  with the bill.
- New dependency: `jspdf`.
- On the Orders table the five action buttons are slightly tighter from the
  `xl` breakpoint so they still fit without squeezing the customer and phone
  fields.

## Pending payments and the consolidated bill

When a customer has several unpaid orders you can now send one bill covering
all of them.

- **Payment status on orders.** Add Order has a **Paid now / Pay later**
  switch (default Paid now). A pay-later order is stored as
  `paymentStatus: 'unpaid'` and shows an **Unpaid** tag (one click marks it
  paid; a multi-item order shows it once and marks every item together). An
  order's details also have a Payment select to set it back to unpaid. An
  order with no value counts as paid, so every existing order stays paid and
  nothing is suddenly owed. Orders imported from Shopify or Odoo are paid.
- **Payments pending** panel on the Orders tab (only while something is owed,
  and across all dates, not just the selected range): one row per customer
  with what they owe and how many orders. Customers are matched by phone (the
  last 10 digits, so `+91 98450 10101` and `098450-10101` are one customer),
  otherwise by name ignoring case. The amount is the same sum the bill shows
  (items, delivery once per order, GST).
- **Consolidated bill** per customer: one statement listing every pending
  order oldest first with its date, one **Total due**, the UPI QR for that
  total (INR with a UPI ID, as for any bill), a view-online QR/link and Send
  via WhatsApp ("here's your statement from X: Rs due for N orders"). The link
  is created once (stored as `statementToken` on the orders, separate from a
  single bill's `billToken`) and reused, even after more orders are added, so
  a link already sent keeps working; generating again refreshes what it shows.
  The server builds it from the owner's own orders (a multi-item order is never
  split) and refuses anything that is not theirs.
- **Mark all paid** on each customer (with a confirmation) once the money is
  in. The statement page shows what was due "as of" the day it was generated,
  so it is not updated automatically after a payment; generate it again to
  refresh it.

Server: `POST /api/bills` also accepts `{ orderIds: [...] }` (1 to 200).

## Bills: fixes to the Orders row and the missing UPI QR

- **Generate Bill overlapped the price.** The new bill button made the
  actions column four buttons wide, wider than its 7.5rem slot on the Orders
  table (from the `xl` breakpoint), so it ran over the Total. The column is
  now 9.5rem, paid for with a smaller Qty column and tighter gaps, so the item,
  customer and phone fields are as wide as before. Checked at 1280, 1440, 1100,
  820 and 390px: nothing overlaps.
- **No UPI QR on the bill.** The QR is, by design, shown only when a UPI ID is
  saved under Settings > Business & GST and the bill's currency is INR, and
  nothing said so. The bill now explains why there is none ("Add your UPI ID in
  Settings..." or "UPI works only for bills in INR"). The note sits below the
  bill and is not part of the image that is downloaded or sent.

## Bills: Generate Bill, WhatsApp send and QR codes

Each order, and each multi-item order as a whole, now has a **Generate Bill**
button (Orders tab). It opens an itemised bill with the business details, line
items, delivery charge, a GST line when GST is on, and the total, plus two QR
codes and ways to send it:

- **Scan to pay (UPI)**: a `upi://pay` QR with the business's UPI ID, name,
  exact amount and the bill reference. Shown only when a **UPI ID** is set
  (new optional field under Settings > Business & GST) and the currency is
  INR; otherwise the bill has no payment QR at all.
- **View bill online**: a QR (and link) to a read-only copy of the bill at
  `/bill/<token>`. The token is 128 random bits, created the first time a bill
  is generated, stored on the order(s) as `billToken` and reused afterwards, so
  links already sent keep working. Generating again refreshes what the page
  shows, on the same link.
- **Send via WhatsApp**: on phones, the share sheet opens with the bill image
  attached; on desktop the image is saved and `wa.me/<number>` opens with a
  short pre-filled message and the bill link. Nothing is sent automatically
  (that needs the paid WhatsApp Business API, which was deliberately
  deferred). Phone numbers are cleaned for `wa.me` (spaces, `+`, leading `0`,
  `0091`; a bare 10-digit number is taken as Indian). With no usable phone
  number the button is disabled with an explanation.
- **Download** saves the bill as a PNG.

How it differs from the original handoff plan, and why:

- The public link is `/bill/<token>`, not `/bill/<orderId>/<token>`. Orders
  live under `users/{uid}/orders`, so the server could not find one from an
  order id alone. Instead the server builds the bill itself from Firestore
  (never from what the browser sends) and stores a snapshot at the top-level
  `bills/{token}` document, and the public page reads only that. Firestore
  rules are unchanged in effect (`bills` is denied to every client, as is
  everything not listed); orders are never exposed or queried publicly.
- The snapshot has no customer phone, no other orders and no inventory or
  financials. A wrong, malformed or unknown token gets the same 404 page.
- The captured bill uses inline hex colours rather than Tailwind classes:
  `html2canvas` throws on the `oklch()` colours Tailwind v4 emits, which broke
  Download and Send in a real browser.
- There is no ESLint in this project (`npm run lint` is `tsc --noEmit`).

New dependency: `qrcode` (+ `@types/qrcode`). New server pieces:
`lib/billStore.ts`, `lib/billHtml.ts`, `lib/billRoutes.ts`; shared logic in
`src/utils/billing.ts` (GST goes through the same `splitSaleForGst` as the
dashboard, with the delivery charge counted once per order).

## Landing page: laptop and phone showcase

Under "A metric-first kitchen operating system" the two separate screenshot
cards are replaced by one composition: the recipe-costing screen on a laptop
with the stock-alerts screen on a phone overlapping its corner (stacked on
phones). Both are real captures of the app on the rupee demo data (the phone
one at a 390px mobile layout), in `public/landing/device-laptop.webp` and
`device-phone.webp`. The recipe and inventory descriptions moved into text
cards with checked points, so all six features are now cards in a 3 x 2 grid.

## Landing page: fewer screenshots, more words

The page had eight app screenshots plus three photos. Now it has three app
screens and the photos:

- **Kept:** the dashboard in the hero (it shows the profit the headline
  promises; the hero used the recipe screen, which now appears only in the
  feature section), the recipe-costing screen and the inventory screen.
- **Replaced with text:** Production, Orders & delivery, GST and Wastage & R&D
  are now cards with a short description and four checked points each, written
  from what the app really does (for example, "Delivery charged to the
  customer vs. fee paid to the courier"). They sit in one row of four.
- The pastries photo is a banner strip above the feature cards instead of
  being squeezed into the Recipe card.
- The unused screenshots (`production`, `orders`, `gst`, `wastage`, `rnd`,
  `add-order`, `add-item`) stay in `public/landing/` in case they are wanted
  again; nothing links to them.

## Landing page: banner and food photos, one section per row

- **Photos added** (`public/landing/`, WebP): the widescreen hero banner
  (`banner-wide`, with a 4:3 `banner-tablet` version for phones and tablets
  through `<picture>`), a pastries photo on the Recipe Engine card, and a
  sourdough photo behind the closing call to action.
- **No two sections side by side.** The hero was text beside a screenshot, the
  FAQ had its heading beside the questions and the price card was split in
  two to fill the width. Each section is now one full-width column: banner,
  then headline and buttons, then the app screenshot; pricing and FAQ are
  centred single columns. Only cards of the same kind (problem cards, the
  four workflow steps, the feature cards) sit in a row.

## Landing page: revised design, wider desktop layout, rupee price

`src/LandingPage.tsx` follows the revised Stitch landing-page design: a
two-column hero (headline left, recipe-costing screenshot right), a
"hidden leaks" problem band, the feature bento, four compact workflow cards,
a wide single-plan pricing card, a two-column FAQ and a closing call to action.

- **Responsive.** The page was a narrow centred column on desktop; content now
  spans up to 1,600px with 48px gutters, and the hero, bento, workflow,
  pricing and FAQ use the extra width. Phone and tablet layouts are unchanged
  in spirit (single column, no horizontal scroll).
- **Price is ₹1,200 / month** (was "Rs.1200"), matching the design and the
  ₹ used throughout the app. The Stripe price behind `STRIPE_PRICE_ID` must be
  ₹1,200 / month in INR.
- **Left out of the design on purpose:** the "Founder Voices" testimonials,
  named case study and results ("food cost variance 8% to 1.5%"), and the
  invented statistics (-22% margin, 4.2h lost a week, 12% waste, +78% target
  margin, 35.7% COGS, +₹115 delivery delta). None of them come from real
  customers or data, so they are not shown; a testimonials section can be added
  once there are real quotes. Also omitted: the stock-photo hero, the
  US/India price toggle, the About / Community / Support / Security links
  (no such pages), the invented browser-bar URL, and "no credit card required"
  (Stripe Checkout collects a card for the trial, so the page says so).
- The hero's secondary button now scrolls to the features instead of opening
  the demo; the demo is still linked from the footer and the FAQ.
- Every screenshot on the page is a real capture of the app on the (rupee)
  demo data in `public/landing/`.

## Demo sandbox: India-specific data

Stockpot is focused on the Indian market for now, so the demo sandbox is now an
Indian bakery (`src/utils/demoData.ts`):

- **Rupees.** Currency is INR (₹). GST is left off in the demo (it can still
  be switched on in Settings). The business address and phone are in
  Bengaluru (+91), and customers have Indian names and +91 phone numbers.
- **Typical Indian prices** (per kg unless noted): maida ₹45, whole wheat
  atta ₹48, sugar ₹48, unsalted butter ₹570, chocolate chips ₹600,
  instant yeast ₹700, milk ₹68 a litre, eggs ₹7 each, bakery box ₹12.
- **Menu:** Butter Croissant ₹150, Chocolate Muffin ₹120 and a Whole Wheat
  Atta Loaf ₹90 (replacing the sourdough loaf), with recipes costed from the
  prices above (₹57.12, ₹51.46 and ₹28.62 a unit). The R&D experiment is now
  an atta croissant trial and atta is a new raw material.
- Everything dependent is still derived, so batch costs, stock and shelf
  stock add up; tests cover the new figures.
- The ten landing-page screenshots in `public/landing/` were retaken, so they
  show rupees too; the GST screenshot is taken with GST switched on.
- **INR is the default currency** for every account (it was USD): it is now the
  first entry in `CURRENCIES`. Other currencies are still in the selector.
- **Landing page price is Rs.1200 / month** (was $24). The Stripe price behind
  `STRIPE_PRICE_ID` must be Rs.1200 / month in INR, or customers will be charged
  something different from what the page shows.

## Landing page: price is $24 / month

The pricing card now shows $24 / month (`PRICE` in `src/LandingPage.tsx`),
matching the Stitch design. The Stripe price behind `STRIPE_PRICE_ID` is set
in Stripe, not in code, and must be $24 / month too or customers will be
charged a different amount than the page shows.

## Landing page: new "Culinary Precision" design

`src/LandingPage.tsx` is rebuilt from the Stitch landing-page design: sticky
header, hero with a framed dashboard screenshot, a three-card problem section,
a bento feature grid, a four-step workflow, a single-plan pricing card, an FAQ
accordion (buttons carry `aria-expanded` / `aria-controls`), a closing call to
action and a footer. Space Grotesk and Inter are loaded only while this page
is open.

The design was checked against the product and corrected where it disagreed:

- **Card required.** The design said "no credit card required", but
  `server.ts` starts the 14-day trial through Stripe Checkout, which collects
  a card. The page now says a card is required and that nothing is charged if
  you cancel before the trial ends.
- **Price.** The design showed $24 / ₹499 with a region toggle; the page keeps
  the live $49 / month (`PRICE` at the top of the file). It must match the
  Stripe price in `STRIPE_PRICE_ID`.
- **Left out** because they don't exist: About and Contact pages, the invented
  browser-bar URL, and the "backed up automatically" claim (the FAQ now says
  what is true: data lives in Google's Firebase cloud, per account).
- **Screenshots** are real captures of the redesigned app on the demo data
  (`public/landing/*.webp`), not hotlinked design mock-ups. The old
  `public/dashboard_mockup.png` and `public/inventory_mockup.png` are removed.
- **Dollars throughout.** The demo sandbox now seeds a USD currency
  (was INR), so the demo and the landing-page screenshots show `$` and match
  the $49 price. The screenshots were retaken.
- Every call to action points to `/app`; Terms and Privacy point to `/terms`
  and `/privacy`.

Tests: `src/__tests__/LandingPage.test.tsx`.

## Demo data: every figure now adds up

The demo sandbox's sample data had numbers typed in that contradicted each
other — e.g. 25 croissants costing 2,085 in production while the recipe costs
about 1.53 a unit, ingredient stock that ignored everything the batches had
used, shelf stock that disagreed with the batches, and every order (even old
ones) left pending. The data now lives in `src/utils/demoData.ts` and every
dependent figure is derived:

- a batch's cost = quantity produced x the recipe's material cost (25
  croissants = 38.31);
- a material's stock = what was bought minus what the batches used (flour
  60,000g bought, 42,750g used, 17,250g left);
- shelf stock = units made after waste minus units ordered, and the batches'
  remaining units are what is left after orders take from the oldest batches
  first, so they sum to the shelf stock (croissants 75 - 56 = 19);
- orders before today are fulfilled, today's are pending;
- thresholds are meaningful, so exactly one material (yeast) shows Low Stock,
  batches with stock are within date, and one muffin batch has a lost unit so
  the yield pill has something to show.

`demoData.test.ts` checks these from first principles (hand-worked figures,
FIFO, day-by-day stock never going negative), and the end-to-end demo test
checks that the Production, Orders, Inventory and Dashboard screens show
figures that reconcile with the seeded data.

## Demo sandbox: clear errors, tidier sample data, end-to-end tests

The demo sandbox stopped working because the Firebase project has the
**Email/Password sign-in provider switched off** (Firebase Authentication >
Sign-in method): the demo signs in as a throwaway email/password user, so the
request is refused with `PASSWORD_LOGIN_DISABLED` and the screen only said
"Failed to initialize demo sandbox". Turning the provider on fixes it; this
change makes the problem visible and the demo safer.

- `src/utils/authErrors.ts` turns Firebase error codes into specific messages
  for Google, email and demo sign-in (provider switched off, unauthorised
  domain, network, rate limit, blocked pop-up, refused database write).
  Email sign-in also now recognises `auth/invalid-credential`.
- If the demo account is created but its sample data fails to save, the
  visitor is signed out instead of being left in an empty app.
- Demo batches that still have stock no longer start out already expired
  (the dashboard opened with "Expired stock: 6 batches").
- `src/__tests__/` runs the real app against an in-memory Firebase
  (`fakeFirebase.ts`): demo sign-in, seeding, every tab rendering, the Add
  Order / Log Production Run modals opening, and both failure paths.

## Every remaining modal and pre-app screen restyled ("Kitchen Operations Platform" skin)

No mockups were supplied for these, so they extend the design already used by
the Add Order / Log Production Run modals and the redesigned screens. Behaviour,
validation and every handler are unchanged; App still owns the state and
submit handlers, and the modals only render them.

- **Restock**, **Discard**, **Add Item** and **Nutrition & Allergens** moved out
  of `App.tsx` into `RestockModal`, `DiscardModal`, `AddMaterialModal` and
  `NutritionModal`, and the small alert / confirm popup into `ConfirmDialog`.
  All use the shared `ModalShell` (bottom sheet on phones, centred card from
  640px, native form submit so Enter works and `required` fields validate,
  close on Cancel / X / backdrop click).
  - Restock also shows the resulting cost per unit.
  - Discard adds a "Use max" shortcut and a "Cost recorded" readout; the icon
    and confirm colour follow the action — coral for wastage, amber for
    Personal Use, teal for Sampling.
  - Nutrition & Allergens keeps the USDA / Open Food Facts lookup, the four
    nutrient fields and the allergen chips (now with `aria-pressed`).
  - The confirm popup is coral with Cancel / Delete; the alert popup is a
    single OK. It stacks above other modals.
- **Quick Select Ingredients** (the recipe editor's bulk picker) now uses
  `ModalShell` too, with a labelled search box and amount fields.
- **Sign-in / sign-up**, the **paywall** ("Start your free trial" / "Subscription
  needs attention") and the **loading** screen moved into
  `src/components/AuthScreens.tsx`: a teal canvas with a soft glow and one
  white card, labelled fields, an error banner with `role="alert"`, and the
  same Google / email / demo-sandbox options as before.
- `ModalShell` gained `tone`, `widthClass`, `closeOnBackdrop` and `onSubmit`
  options (Add Order and Log Production Run are unaffected).
- Not restyled: the public landing, terms and privacy pages (marketing pages,
  not part of the app).

## Settings redesign ("Kitchen Operations Platform" skin)

The Settings screen now follows the Stitch settings design. Only real settings
are shown: the mockup's FSSAI licence, GSTIN, tax-classification scheme,
KOT/thermal printers and station chits, staff permissions, telemetry and
"Discard Changes" have no counterpart in the app and were left out.

- **Layout**: a section list on the left (a scrolling chip row on phones)
  replaces the dropdown, with counts where they mean something (GST on,
  connected integrations, number of categories). The same five sections and
  the same `activeSettingsTab` state as before; Save Changes is unchanged.
- **Business & GST**, **Integrations**, **App Customisation**, **User
  Account** and **Inventory Categories** are restyled as cards with status
  pills (GST Active/Off, Shopify Connected / Setup required, connected count).
  Every field, toggle, connect/disconnect action, the billing link and Sign
  Out keep their existing behaviour. Form fields now have real labels.
- **Inventory Categories**: the add box is a controlled input (it used to
  read and clear the DOM node by id); Enter and the + button both add.
- **Brand colour** (was "Theme Colour"): the swatches were a set of brown
  tones left over from the old look; they are now the Stockpot palette plus the
  previous default. The label says what it drives — the shared nutrition
  cards — since the app's own colours come from the theme, not this setting.

## Add Order and Log Production Run modals redesign ("Kitchen Operations Platform" skin)

Both modals now follow the Stitch modal designs, sharing one frame
(`src/components/ModalShell.tsx`): a bottom sheet on phones and a centred card
from 640px up, with a teal accent bar, an icon tile + title + mono subtitle,
a scrolling body and a pinned Cancel / primary-action footer. It is a proper
`role="dialog"` with an accessible title and a labelled Close button. Form
logic, validation and save behaviour are unchanged. The mockups' station /
line-lead pickers, prep slot, "Repeat Last", and live-sync footers have no
counterpart in the app and were left out.

- **Add Order**: a − / + quantity stepper, how many units of the chosen item
  are available (coral at zero) with its unit price, a three-column
  date / customer / phone row, and the order total in the mono face.
- **Log Production Run**: the same stepper, a per-item material cost when
  logging several items, and the yield section reworked into a
  "Yield & waste accountability" card showing expected yield, sellable units
  and waste (with a "% yield" / "100% target met" badge). The cost preview now
  also shows cost per unit. The primary button is teal instead of amber.

## Recipes, R&D and Wastage redesign ("Kitchen Operations Platform" skin)

The Recipes & Menus, R&D Lab and Wastage tabs now follow the Stitch designs.
Only real data is shown: the mockups' recipe codes, batch yields, station and
handler columns, "logged by" avatars, sensory-panel and tasting-note cards,
equipment/station breakdowns, AI recommendations, trial statuses and Export
buttons have no counterpart in the app and were left out.

- **Menu & Master Recipes**: headline cards (menu items, average food cost,
  highest-margin item, items needing review), a name search and a margin
  filter, and restyled item cards with sale price, shelf life, servings and
  the 3.5x price suggestion as one tidy row. The recipe editor keeps Quick
  Add, per-category adds, the cost and nutrition estimate, and now shares one
  row component for ingredients and packaging; the delete button on each line
  is always visible instead of only on hover. Cost/margin maths lives in
  `src/utils/menuStats.ts` (previously repeated four times in the view). The
  nutrition-card share flow is unchanged.
- **R&D & Test Kitchen**: headline cards (sessions, total trial cost, this
  month's burn, distinct materials tested), a session search, and session
  cards showing the date, each material's cost and the session's total. Maths
  in `src/utils/rndStats.ts`. Fixed: the "No R&D sessions logged" empty state
  used to appear whenever nothing was logged for the Orders date filter, even
  while sessions were listed; it now shows only when there are no sessions.
- **Wastage & Loss Ledger**: headline cards (total loss, incidents split
  raw/finished, primary reason, loss as a share of production cost), search,
  reason, category-tab and date filters, a paginated ledger with unit cost
  and cost impact, and a "Loss by Reason" breakdown. Maths in
  `src/utils/wastageStats.ts`. Fixed: the old table's type badge never got
  its colour because of a stray escaped `${...}` in its class name.
  Wastage is still logged from Inventory (Discard) and Market Stock, as
  before — the mockup's "Log Waste Incident" button has no equivalent flow.

## Production Runs redesign ("Kitchen Operations Platform" skin)

The Production Runs tab now follows the Stitch production design. Only real
data is shown: the mockup's run numbers, SKU/rack codes, commissary statuses,
oven/equipment utilisation, scrap-ratio gauge, Export CSV and Batch
Calculator have no counterpart in the app and were left out.

- **Headline cards** (all time): Total Runs (with runs this week), Units
  Baked (with sellable units and overall yield), Total Prod. Cost (with
  average cost per unit) and Finished Goods (SKUs and units on shelf, with
  a freshness-alert count). Figures live in `src/utils/productionStats.ts`.
- **Market Stock & Freshness** keeps all four actions (Add to Order,
  Personal Use, Sampling, Discard) and now shows a Fresh / Check freshness /
  Expired badge and the age of the oldest unsold batch per item.
- **Runs table**: batch date and time, recipe, produced, a yield pill
  (sellable share of what was produced, flagging waste), batch cost, shelf
  expiry (marked Due / Expired while stock from the batch remains) and a
  status pill (in stock / check freshness / expired / sold out). Sessions
  keep their grouped header and Delete Session; sessions are never split
  across pages.
- **Filters and paging**: the existing recipe filter plus a date range,
  a "n of m runs" count, Clear filters, and 12-per-page pagination.
- The retired **Purpose** column now only appears when a listed run still
  carries one from before purpose was removed.
- The run-status pill logic moved from `SummaryView` to
  `src/utils/productionStats.ts` so the dashboard and this tab share it.

## Orders redesign ("Kitchen Operations Platform" skin)

The Orders tab now follows the Stitch orders design. Only real data is
shown: the mockup's order numbers, SLA timers, surge multipliers, dispatch
window, courier-partner breakdown, "Out for Delivery"/"Cancelled" statuses
and Export Manifest have no counterpart in the app and were left out.

- **Headline cards** for the selected date range: Total Orders (a
  multi-item order counts once, not once per item), Revenue Booked (items +
  delivery charged, same rule as the dashboard's income), Courier Cost
  (with the net of delivery charged vs. courier fees) and Pending
  Fulfilment. Figures live in `src/utils/orderStats.ts`; delivery charge and
  fee are counted once per order group.
- **Filters**: date range with Today / 7 Days / 30 Days shortcuts (the
  active one is highlighted), search across customer, phone, item and
  address, and All / Pending / Fulfilled tabs with counts. A multi-item
  order stays whole when any of its items matches.
- **Day cards** show orders, items and revenue per day. Each row keeps its
  inline editing (item, quantity, customer, phone) and adds a status pill,
  a delivery-method chip and the line total; actions are always visible.
  Multi-item orders keep their container with the order total and
  Fulfill All / Delete All. The delivery details panel now shows the
  delivery margin (charged to customer minus paid to courier) on courier
  orders.
- **Layout**: one row layout for every screen size — stacked cards on
  phones and tablets, a table-style row from 1280px up.
- `MetricCard` moved out of `SummaryView` into `src/components/MetricCard.tsx`
  so the dashboard and Orders share it.

## Inventory redesign ("Kitchen Operations Platform" skin)

The Inventory tab now follows the same Stitch design as the dashboard. Only
real data is shown: the mockup's vendor names, bin codes, week-over-week
value change, cold-store/dry-store cards and SKU-code column have no
counterpart in the app and were left out rather than faked.

- **Header cards**: a "Critical Stock Alert" card spotlights the material
  furthest below its threshold (with a Restock button that opens the
  existing restock flow; a green "All stocked up" card when nothing is
  low), plus Tracked SKUs, Under Threshold and Raw Inventory Value
  (stock on hand x cost per unit).
- **One searchable table** replaces the per-category tables: search by
  name, filter by category / status / unit, sort, and 15-row pages. A
  Category column (editable) replaces the old "Uncategorized Items"
  section, so materials with an unlisted category stay visible and can be
  reassigned.
- **Status pills** — Low Stock (same rule as the header alert: threshold
  > 0 and stock at/below it), Reorder Soon (within 25% above the threshold)
  and In Stock — plus a Total Value column. Rules live in
  `src/utils/inventoryStatus.ts`.
- **Unchanged behaviour**: inline editing of name, stock, threshold, cost,
  GST %, unit (with the same stock/cost/threshold conversion) and expiry;
  Restock, Nutrition, Discard and Delete actions.
- **Add Item / Import CSV** now target the category currently selected in
  the filter (or the first category when viewing "All Categories"), since
  there are no per-category sections any more.

## Dashboard redesign ("Kitchen Operations Platform" skin)

Re-skinned the dashboard and the app shell around it from a Stitch design
(teal brand, slate-navy ink, light-teal canvas behind white cards, Manrope
for text and JetBrains Mono for every figure that has to line up). Only
real app data is shown — the mockup's placeholder content (a named chef,
a monthly profit target, barcode scanning, a "lunch service" picker) has
no counterpart in the app and was left out rather than faked.

- **Theme** (`src/index.css`): brand `primary` is now teal `#00797B`
  (previously bread-brown), matching the new logo, plus `ink`, `muted`,
  `coral` and `margin` tokens, Manrope/JetBrains Mono, a `#EAF4F3` canvas
  and a `.surface-card` (border-less white card with a soft ambient
  shadow). This re-colours every view that uses `primary`/`surface`; the
  amber accents used on a few screens (e.g. Production) are unchanged.
- **Shell** (`App.tsx`): the sidebar moves from the right to the left and
  carries the Stockpot mark and the bakery's own name/logo; the header
  becomes a slim bar with low-stock / freshness alert pills (compact
  count badges below `xl`, and the same hover popovers as before, incl.
  discarding a batch), currency, signed-in user and sign-out; mobile gets
  a pill-style bottom nav and a teal production-run FAB. The bakery's
  name/logo shows in the mobile header when set.
- **Dashboard** (`SummaryView.tsx`): title + period controls card;
  Cost of Goods Sold / Production Cost / Delivery Expenses / Wastage
  cards with supporting stats (share of income, cost per run, courier
  deliveries — grouped orders count once); GST cards when GST is on;
  a grouped-bar Financial Trends chart; a Recent Production Runs table
  (yield %, cost, and freshness/remaining status, with a Log Production
  Run button); a Net Profit card that lays out income − COGS − couriers −
  wastage; a Low Stock card whose Restock button opens the existing
  restock flow; and a Freshness card for unsold batches to check or
  discard. The first-run onboarding steps and the custom date range are
  kept.
- **Dropped from the old dashboard**: the separate "Total Income" card
  (income now leads the Net Profit breakdown), and the "Items on Menu" /
  "Dates with Data" counters (orders and items sold are shown under Net
  Profit).

## Weight <-> volume unit conversion

Recipes and raw materials could mix weight (g/kg) and volume (ml/l) units
freely — e.g. a recipe requirement in ml for a material stocked in kg —
but `convertAmount` only ever handled conversions within the same family
and silently left the amount unchanged for any other pair, quietly
understating or overstating cost and usage.

- `UNIT_CONVERSIONS` (src/utils/conversions.ts) now converts weight <->
  volume assuming 1g = 1ml (water's density). Exact for water, a
  reasonable approximation for many kitchen liquids, but not accurate for
  anything meaningfully denser or lighter than water (oil, honey, syrup,
  etc.) — chosen as a simple, no-setup default over adding a per-material
  density field.
- `ProductionRunModal`'s cost preview had its own separate, duplicated
  conversion function with the same weight/volume gap (and no cross-family
  handling at all) — replaced with the shared `convertAmount` so the
  preview matches what actually gets saved and what every other cost
  calculation in the app uses.
- The Inventory tab's material unit-switcher (which recomputes stock/cost
  when a material's unit changes) reads from the same table, so switching
  a material between weight and volume units now converts its stock
  correctly too, instead of only relabeling the unit and leaving the
  numbers as-is.

## Stockpot logo

Added the real Stockpot logo (previously the landing page and login screen
used generic lucide icons — ChefHat, Utensils — as placeholders).

- `public/logo-icon.png`: the pot mark alone, square, transparent
  background — used as the browser favicon, the landing page nav, and the
  initial loading screen.
- `public/logo-full.png`: pot mark + "STOCKPOT" wordmark — used on the
  login/sign-up screen in place of the old icon-in-a-box + text heading.
- Left the app's own "Recipes" tab icon and the per-bakery logo shown once
  signed in (`settings.logo`, the bakery's own branding) unchanged — those
  are a different thing from Stockpot's own product identity.

## Production-run/order redesign: stock as the source of truth

Live use of the multi-item feature below surfaced a deeper mismatch:
production runs were tagged with a "purpose" at bake time (customer order /
market stock / sampling / personal use), but real bakeries decide what a
batch is for *after* baking, at order or consumption time. This redesign
makes `finishedGoodsStock` the single hard cap everything else reads from,
instead of a purpose picker deciding whether stock even exists.

- **Production logging**: the purpose picker is gone — a run is just
  recipe + quantity, and every run adds to stock. The old "customer order"
  auto-link (and its one-time backfill tool) is retired for new runs;
  `purpose` stays on existing records for historical display only, and
  deleting an old run still reverses stock correctly whether or not it
  used to add any (see LEGACY_STOCK_PURPOSES).
- **Orders are hard-capped to stock, claimed at creation**: adding an order
  (now a single "Add Order" button — the separate "Multi-Item Order"
  button is gone) validates the requested quantity against
  `finishedGoodsStock` and claims it atomically with the order, instead of
  a later "Fulfill" step doing the deduction. `fulfillOrder` is now a plain
  completion status with no inventory effect, and its old raw-material
  fallback is gone — if there isn't enough stock, the fix is logging
  another production run. Editing an order's item/quantity inline
  re-balances the claim; deleting an order (one at a time or via Reset)
  restores it. Shopify/Odoo-imported orders claim stock the same way,
  clamped at 0 rather than rejected, since an external sale can't be
  un-sold.
- **Market Stock**: the old "Finished Goods In Stock" chip list is now a
  proper section with three actions per item — Discard (unchanged),
  and new "Personal Use"/"Sampling" quick actions that route through the
  existing wastage-log mechanism (already excluded from income) with a
  preset, editable reason.
- **Freshness alerts**: a new pure urgency tiering (`fresh`/`aging`/
  `expired`) in `stockAging.ts` extends the old expiry-only alert to also
  flag batches with no known expiry that have simply been sitting a
  couple of days, surfaced in both the header alert and Market Stock.
  UI-only for now, but built as the one detection function a future push
  channel can reuse unchanged.
- **Regression fix**: `finishedGoodsStock` now being claimed at order
  creation (not fulfillment) made a raw-material-usage projection in the
  Inventory tab stale — it was projecting future material draw for
  unfulfilled orders, which can no longer happen since materials are
  deducted exactly once, at production time. Left uncorrected it would
  have under-reported remaining raw-material stock and could trigger false
  low-stock alerts. Fixed by dropping orders from that projection
  entirely (experiments still correctly count, since they never deduct
  real stock).

## Multi-item orders & production runs

A customer order is often for several different items ("2 cakes and 3
cookies"), and a single baking session often makes several different
things at once. `Order` and `ProductionRun` were both single-item
(`menuItemId`/`recipeId` + one `quantity`) — this feature adds multi-item
support to both, without restructuring either into arrays of line items.

- **Data model**: `Order.orderGroupId` and `ProductionRun.productionSessionId`
  are both optional and additive — undefined means "not part of a group,"
  which is every order/run that existed before this feature and every
  single-item one since. Chosen over restructuring into arrays specifically
  so every existing calculation that operates on one order/run at a time
  (`fulfillOrder`, inventory usage, `getFinancialsForRange`, the
  customer-order-to-production auto-linking, GST rollup, nutrition rollup)
  keeps working completely unchanged, and so per-item actions — a partial
  refund on one item from a multi-item order, discarding one bad batch from
  a session that also made other things — stay natural, since every
  document is still fully independent underneath the grouping.
- **Logging a production run**: the modal now accepts multiple
  recipe+quantity rows in one submission. Each row still becomes its own
  independent `ProductionRun` document via the existing single-run save
  path (materials deduction, finished-goods stock, customer-order
  auto-linking, all unchanged) — rows sharing a submission just get a
  common `productionSessionId`. Rows save sequentially, not atomically: a
  failure partway through leaves the earlier rows saved rather than rolled
  back, and a retry reuses the same session id instead of splitting the
  group.
- **Adding an order**: a new "Multi-Item Order" flow alongside the existing
  quick "Add Order" — shared date/customer fields plus one or more
  menu-item+quantity rows, saved as one atomic write (unlike production
  runs, a plain `Order` document has no side effects to partially unwind,
  so there's no reason to allow a partial group here).
- **Orders tab / Production Log display**: orders and runs sharing a group
  render together in a clustered container with a "(N items)" header and
  group-level bulk actions (fulfill/delete all, delete session), instead of
  as unrelated rows. The Expired Batches list also shows what else was made
  in the same session, so discarding one bad batch is an informed choice.
  Grouping logic (`clusterByGroupId`) is a single generic, unit-tested
  utility shared by both views rather than two parallel implementations.
- **Financials**: `getFinancialsForRange` now attributes `deliveryCharge`/
  `deliveryFee` once per `orderGroupId` rather than once per document —
  a group's members share one physical delivery, so summing every
  document's value would have multiplied a shared charge by the group
  size. The fix finds the actual value regardless of which member of the
  group it was entered on, so no UI changes were needed: delivery info is
  added the same way for every order, grouped or not, via the existing
  per-order inline editor.

## Shareable nutrition card (step 5 — final step of the feature)

Last step of the Nutrition & Allergen Info feature: a "Share Nutrition
Card" button (Salad icon, next to Duplicate/Delete) on each menu item,
generating a PNG the owner can send a customer via WhatsApp, Instagram, or
anywhere else.

- New `html2canvas` dependency (checked it wasn't already present first),
  dynamically imported only when a card is actually generated — it's a
  sizeable library and ends up in its own ~200KB chunk rather than
  inflating every page load.
- New `src/components/NutritionCard.tsx`: a plain presentational
  nutrition-facts-style card (business name/logo, item name, per-serving
  calories/macros, allergen badges, a "Partial estimate" note when
  `hasIncompleteData`, and the required disclaimer verbatim on every
  card — imported from `nutritionCalculations.ts`'s `NUTRITION_DISCLAIMER`
  rather than duplicated as a string). Rendered off-screen (`position:
  fixed` with a large negative offset — not `display: none`, which
  html2canvas can't capture) purely to be captured, never shown directly.
- Clicking the button before an item's Servings field is set shows a
  clear prompt instead of exporting a misleading "0 calories" card, since
  the rollup can't do anything meaningful without a yield to divide by.

---

## Menu item nutrition rollup view (step 3 of the feature)

Fourth step built (numbered per the feature's original build order — step
4, nutrition lookup, was built first; see below) of the Nutrition &
Allergen Info feature: the per-recipe nutrition estimate shown on the Menu
tab, next to the existing Recipe Cost card.

- Added an editable "Servings" field to each menu item (`MenuItem.servings`
  already existed on the type but had no UI anywhere to set it — needed
  here since it's the yield `calculateRecipeNutrition()` divides by).
- The expanded recipe editor now shows a "Nutrition (Est.) / Serving" card
  alongside Recipe Cost: calories/protein/carbs/fat per serving, allergen
  tag badges, and a "Partial" badge when `hasIncompleteData` is true. When
  servings hasn't been set yet, it shows "Set servings above to estimate"
  instead of a confidently-wrong zeroed number.
- Computed on the fly from the current recipe on every render (matching
  how Recipe Cost is already computed inline, no memoization) — nothing
  is stored, so it can't go stale when a material's nutrition data or the
  recipe itself changes.

---

## USDA + Open Food Facts nutrition lookup (step 4 of the feature)

Third step built (step 3, the menu item detail rollup view, is still
pending) of the Nutrition & Allergen Info feature: a "Look up" search in
the Nutrition & Allergens modal that queries both free data sources and
lets the owner pick a result to pre-fill the form from.

- New `lib/nutritionSearch.ts`: `searchUsda()` and `searchOpenFoodFacts()`,
  each normalizing its source's response into a shared
  `NutritionSearchResult` shape. USDA is restricted to Foundation/SR Legacy
  data types (generic ingredients, matching its intended use here) and
  never carries allergen data; Open Food Facts is the primary allergen
  source, with its `en:`-prefixed tags mapped onto this app's fixed
  `ALLERGEN_TAGS` (documented as a deliberate, non-exhaustive best-effort
  mapping — e.g. `en:gluten` -> `wheat`). Covered by
  `lib/__tests__/nutritionSearch.test.ts` (the pure normalization logic;
  the actual HTTP calls aren't mocked/tested).
- Two new authenticated routes in `server.ts`:
  `GET /api/nutrition/search-usda` and `GET /api/nutrition/search-openfoodfacts`,
  each wrapped in its own try/catch per this codebase's established
  "one unguarded external call crashed the whole server" lesson. The USDA
  route requires `USDA_API_KEY` (new env var, documented in `.env.example`
  and the README) and fails with a clear "not configured" error without it;
  Open Food Facts needs no key.
- **The client queries both routes in parallel for every lookup, never one
  as a fallback for the other** — USDA has no allergen data at all, so a
  fallback chain that only tried Open Food Facts when USDA came up empty
  would rarely actually reach the app's one allergen source in practice.
  Both result lists (and either source's own failure) are shown side by
  side in the modal, so the owner can pick from either.
- Picking a result pre-fills the form (still fully editable afterward,
  since no database perfectly matches a specific brand/supplier) and
  records which source it came from, shown in the modal as the visible
  `nutritionSource` the data model already had a field for.

**Known limitation:** this environment's outbound network policy blocks
both `api.nal.usda.gov` and `world.openfoodfacts.org`, so the API
integration could not be exercised against live traffic while writing it.
The request/response shapes match each API's stable, documented contract,
but treat this as unverified against real responses until it's been
smoke-tested from an environment that can actually reach them.

---

## Nutrition & allergen manual entry UI (step 2 of the feature)

Second step of the Nutrition & Allergen Info feature (step 1 added the data
model and calculation module — see below): a "Nutrition & Allergens" modal
on the Inventory tab, so a business owner can manually enter this data per
material with no external API dependency yet.

- `useInventoryActions.ts` gained the modal's state (mirroring the existing
  Restock modal's pattern exactly) and two handlers: `openNutritionEditor`
  pre-fills the form from whatever a material already has, and
  `saveNutritionInfo` writes it back via the existing `patchMaterial`.
  Nutrition is only written when at least one macro field was filled in —
  leaving all four blank means "no data" (so recipe rollups correctly flag
  it incomplete), not "zero calories". Allergens save exactly as selected,
  including an empty selection.
- New icon-only "Nutrition & allergens" button next to Restock/Discard on
  each Inventory row, opening the modal with calorie/protein/carb/fat
  inputs (labeled per the material's actual basis unit — g, ml, or pcs)
  and an `ALLERGEN_TAGS` multi-select.

Not yet built: the menu item detail rollup view, USDA/Open Food Facts
lookup-and-fill, and the shareable nutrition card.

---

## Nutrition & allergen data model + calculation module (step 1 of the feature)

First step of the planned Nutrition & Allergen Info feature (full spec
handed off separately): the data model and pure calculation module, with
no UI yet.

- `RawMaterial` (`types/index.ts`) gained `nutrition` (calories/protein/
  carbs/fat per 100g/ml), `nutritionSource` ('usda' | 'openfoodfacts' |
  'manual', display-only), and `allergens` (free-form string array,
  validated against `ALLERGEN_TAGS` at rollup time rather than at the type
  level, since it may hold values from an external API before cleanup).
  All optional — existing materials are unaffected.
- New `src/utils/nutritionCalculations.ts`: `ALLERGEN_TAGS` (the fixed,
  India-and-US-covering allergen tag list) and `calculateRecipeNutrition()`,
  a pure per-serving nutrition + allergen-union rollup for a recipe, mirroring
  the existing recipe-cost rollup pattern (reuses `convertAmount()`, never
  reimplements unit conversion). Handles a material stocked in a different
  unit than its nutrition basis (e.g. stocked in kg, nutrition per 100g),
  missing/zero yield without dividing by zero, and flags `hasIncompleteData`
  whenever any ingredient lacks nutrition data so the UI never presents a
  partial estimate as a complete one. `MenuItem` itself stores no nutrition
  field — it's always computed on the fly from the current recipe, so it
  can't go stale.
- Covered by `src/utils/__tests__/nutritionCalculations.test.ts` (16 cases:
  zero/negative/missing yield, unit-family conversion for kg/l/pcs-stocked
  materials, missing materials, missing nutrition data, allergen
  union/dedup, and an end-to-end multi-ingredient recipe).

Not yet built (later steps of the same feature): material edit UI for
nutrition/allergen entry, the menu item detail rollup view, USDA/Open Food
Facts lookup-and-fill, and the shareable nutrition card.

---

## Removed the Summary tab's Inventory Status table

A previous fix made this table actually render (it had been dead code —
see the entry below), but real usage surfaced a deeper problem: its
"Used in Period" figure only counts orders that are still unfulfilled
(a deliberate choice elsewhere in the app, to avoid double-counting stock
already deducted at fulfillment), so it reads 0 for any business that
promptly fulfills orders — the normal case — making "Initial Stock" and
"Current Stock" identical too. Redesigning it to show real period
consumption was one option, but the Inventory tab already shows live
stock levels per material, making this table redundant. Removed it
(and the now-unused `sortedRemainingInventory`/`summaryInventoryUsage`
props and icon imports that only it needed).

---

## Fixed the Summary tab's Inventory Status table (was always empty)

The table at the bottom of the Summary/dashboard tab (`SummaryView.tsx`),
meant to list every material's stock status for the selected period, was
dead code that never rendered a single row:

- It grouped materials by comparing `category` against the hardcoded
  literals `'raw'`/`'packaging'`, but materials actually store category as
  `'Raw Materials'`/`'Packaging Materials'` (or any custom category a user
  adds) — so the filter always matched zero items, for every business.
- Even had that matched, the row JSX read `item.currentStock`,
  `item.usedInPeriod`, and `item.minStock`, none of which exist on
  `remainingInventory` entries (which expose `remaining`, `used`, and
  `threshold`) — it would have crashed immediately.

Fixed by grouping over the real `categories` list (plus an "Uncategorized"
fallback for orphaned materials, matching `InventoryView.tsx`'s own
pattern), and using the correct fields: `item.remaining` for current stock
and the low-stock check (matching `InventoryView.tsx`'s
`(threshold ?? 0) > 0 && remaining <= threshold` logic), and
`summaryInventoryUsage[item.id]` — a period-filtered usage figure that was
already computed in `App.tsx` but, like this table, never actually wired
up anywhere — for "Used in Period".

---

## Hide GST % column in Inventory when GST is off

The Inventory table's "GST %" column (and its per-material input) showed
unconditionally, even for businesses with GST switched off in Settings —
a stray, meaningless field for the common case. It now only renders when
`settings.gstApplicable` is true, matching the Summary tab's GST cards.

---

## GST tracking added

Added optional GST (Goods & Services Tax) tracking, off by default:

- `src/utils/gstCalculations.ts` — new pure module: `splitSaleForGst()` (splits
  a sale amount into base + GST, for either GST-inclusive or GST-exclusive
  menu pricing) and `calculateMaterialGstPaid()` (sums input tax paid on
  consumed materials, from each material's own `gstRate`). Covered by
  `src/utils/__tests__/gstCalculations.test.ts`.
- `BakerySettings` gained `gstApplicable`, `gstRate`, `gstPricingMode` — wired
  through `useSettingsListener.ts`'s default/Firestore mapping so they
  actually load, not just `useSettings.ts`'s save path.
- `getFinancialsForRange` in `App.tsx` now also returns `gstCollected`
  (output tax on sales, using the module above) and `gstPaid` (input tax on
  materials used), additively — the existing `income`/`expenses`/`profit`
  numbers are unchanged.
- Settings → Business Settings: a new GST card (toggle, rate, inclusive/
  exclusive pricing mode), right after Business Profile.
- Inventory: a per-material editable "GST %" column, replacing what used to
  be a write-only field (`RawMaterial.gstRate` existed but had no UI
  anywhere — only a hardcoded 5% fallback in the restock modal's display).
- Summary: "GST Collected" and "GST Paid" cards, shown only when GST is
  switched on.

---

## Rebranded to Stockpot; broadened target market beyond bakeries

Renamed the product from "Bakery Manager" to **Stockpot**, and broadened
user-facing copy from bakery-specific language to general food-business
language, to reflect a wider target market: home chefs and small online
food stores, not just bakeries.

Updated across: the landing page (nav, hero, features, pricing card,
footer — including removing an unverifiable "hundreds of bakeries" claim
already flagged in an earlier entry), the Terms/Privacy page nav and
`[PRODUCT NAME]` placeholders, the login screen, loading state, paywall
copy, sign-out text, demo seed data, default business-name fallbacks,
the Settings business-profile section (labels, placeholders, the "Master
Baker" badge → "Business Owner"), production-run copy in `ProductionView`
and `ProductionRunModal` ("baking session" → "production run"), and the
downloaded CSV template filename.

**Deliberately left unchanged:** the internal `BakeryApp` React component
name and the `users/{uid}/settings/bakery` Firestore document path — both
are internal identifiers with zero user visibility; renaming them is a
cosmetic-only change carrying real risk (a Firestore path rename would need
a data migration for any existing users) for no actual benefit. Also left
untouched: `docs/CHANGELOG.md`'s historical entries (accurate to what
happened at the time) and the two pre-existing planning documents
(`docs/commercialization_roadmap.md`, `docs/home_chef_product_spec.md`),
which are strategic references, not live product copy.

---

## Single-plan pricing + 14-day free trial

The landing page previously advertised three pricing tiers (a $0 "Hobbyist"
free tier, a $49 "Bakery Pro" tier promising a 14-day trial, and a $149
"Team" tier promising multi-user roles and multiple locations) — none of
which the backend actually supported. It billed exactly one plan, with no
trial, and no multi-user support at all. A customer landing on that page
would have been promised things the product couldn't deliver.

Fixed by decision: ship one real plan, with a real 14-day free trial,
and mark anything beyond that as "coming soon" rather than advertising it
as available:

- `server.ts`: `create-checkout-session` now passes
  `subscription_data.trial_period_days` (a single `TRIAL_PERIOD_DAYS`
  constant) — but only for a customer's first-ever subscription attempt
  (`!existing.stripeCustomerId`), so canceling and resubscribing doesn't
  grant a second free trial. The webhook handler already stored whatever
  status Stripe reported for the subscription (`trialing`, `active`, etc.)
  dynamically, and `hasActiveAccess()` already treated `trialing` as valid
  access — so no further changes were needed there to support trials
  correctly.
- `src/LandingPage.tsx`: replaced the three-tier pricing grid with a single
  plan card matching what's actually billed, removed the unverifiable
  "hundreds of bakeries" customer claim, and wired the four previously
  non-functional CTA buttons ("Join Waitlist", "Request Early Access", etc.)
  to actually link to the app's signup/trial flow.
- Updated paywall copy in `App.tsx` and the Settings billing section to
  reflect "start your free trial" rather than "subscribe now" language.

---

## Legal pages added; billing redirect URL bug fixed

Added `/terms` and `/privacy` routes (`src/TermsPage.tsx`,
`src/PrivacyPage.tsx`), linked from the landing page footer and from the
paywall screen shown to unsubscribed users. **These are draft templates,
not finished legal documents** — every `[BRACKETED]` placeholder needs real
values, and the content needs review by a lawyer before charging real
customers. Privacy and consumer-protection requirements vary significantly
by jurisdiction (GDPR, CCPA, etc.) in ways a template can't account for.

Also fixed a real bug found while wiring up the legal pages: the Stripe
billing redirect URLs (`success_url`, `cancel_url`, `return_url` in
`server.ts`) pointed at `/` — the marketing landing page — instead of `/app`,
where the actual application lives. A customer completing checkout would
have landed back on the marketing page instead of the app they just paid
for.

---

## Stripe billing added

Added subscription billing so this app can be sold as a paid product rather
than run as a single internal tool:

- `lib/stripe.ts` — lazily-initialized Stripe client. Deliberately not
  initialized at import time: if billing isn't configured yet, the rest of
  the server still boots and serves every non-billing route normally.
- `lib/subscriptionStore.ts` — subscription status stored at
  `users/{uid}.billing`, written only by the server (checkout completion or
  a Stripe webhook), never by the client.
- Server routes: `GET /api/billing/status`, `POST
  /api/billing/create-checkout-session`, `POST
  /api/billing/create-portal-session` (all authenticated + CSRF-protected),
  and `POST /api/billing/webhook` (Stripe-signature-verified, registered
  with `express.raw()` *before* the global `express.json()` middleware,
  since signature verification needs the exact raw body bytes).
- **Closed a real security gap found while implementing this:** the existing
  `firestore.rules` wildcard let the owner of a `users/{uid}` document write
  to it directly — harmless before, but a real hole once that document holds
  server-controlled billing status (a client could otherwise just set their
  own `billing.status` to `"active"` and get free access). Fixed by denying
  all client writes to the top-level `users/{uid}` document; nothing in the
  app legitimately needed that access (verified by search before changing —
  all real app data lives in subcollections, which keep their existing
  write access).
- Client: `useBilling` hook, a paywall gate in `App.tsx` shown to signed-in
  users without an active/trialing subscription, and a "Manage Billing"
  section in Settings that opens the Stripe Customer Portal.
- Tests: `lib/__tests__/subscriptionStore.test.ts` (mocking
  `firebase-admin/firestore`), covering default status, merge-write
  behavior, and the access-check logic.

---

## Integration credentials moved from local SQLite to Firestore

`lib/integrationStore.ts` previously stored encrypted Shopify/Odoo
credentials in a local SQLite file (`data/integrations.db`) on the server's
disk. That's fine for a single personal-use instance, but becomes a real
liability the moment this app has paying customers depending on uptime: a
local file doesn't survive a redeploy on most platforms unless a persistent
volume is explicitly attached, and it can't be shared across multiple server
instances if the app ever needs to scale horizontally.

Moved to Firestore instead (`users/{uid}/integrationCredentials/{provider}`,
written via the Firebase Admin SDK, which bypasses Firestore security
rules — client-side access to that subcollection is explicitly denied in
`firestore.rules`). This removes the disk dependency entirely: the app works
identically on any number of server instances, on any hosting platform,
including ones with ephemeral/serverless compute.

Side effects of this change:
- `saveCredentials`/`getCredentials`/`deleteCredentials` are now `async`
  (Firestore Admin SDK calls are Promise-based; the old SQLite calls were
  synchronous). All 9 call sites in `server.ts` were updated to `await` them.
- The `better-sqlite3` dependency (and its native-build toolchain) was
  removed entirely — one fewer native dependency to worry about across
  different deployment platforms/architectures.
- Added `lib/__tests__/integrationStore.test.ts`, mocking
  `firebase-admin/firestore`, covering path construction, the
  encrypt/decrypt round trip, and confirming plaintext secrets never appear
  in the stored payload.

---

## Security, structure, and correctness remediation

A multi-phase cleanup covering security, repo hygiene, dependencies, code
structure, testing, and a set of real functional bugs found along the way.

**Security (Phase 1):**
- Removed a Gemini API key that was being inlined into the client-side JS
  bundle via Vite's `define` — anyone could read it from the shipped bundle.
- Shopify/Odoo credentials no longer live in client-readable cookies. They're
  now encrypted (`lib/crypto.ts`) and stored server-side (`lib/integrationStore.ts`),
  keyed by the authenticated Firebase user (`lib/auth.ts` verifies Firebase ID
  tokens on every integration request).
- Added CSRF protection (`lib/csrf.ts`) on state-changing routes.
- Stopped accepting Shopify client secrets via URL query string.

**Dependencies (Phase 3):** resolved critical/high-severity CVEs via `npm
update`; migrated `firebase-admin` 13 → 14 (a breaking API change — modular
subpath imports replaced the old `admin.*` namespace object).

**Structure (Phase 4):** `App.tsx` was 3,837 lines with 78 `useState` calls
and every handler defined inline. Extracted into eight feature hooks under
`src/hooks/` (see `docs/ARCHITECTURE.md` for the pattern) — down to ~2,300
lines. Also hoisted `SidebarTabButton`/`BottomNavButton` out of the render
body to module scope (they were being redefined as new component instances
on every render, a classic remount/state-loss anti-pattern caught by
`eslint-plugin-react-hooks`'s newer rules).

**Testing & CI (Phase 5):** added Vitest, ESLint (flat config, TypeScript +
React Hooks rules), and a GitHub Actions workflow running type-check → lint →
test → build on every push/PR.

**Real bugs found and fixed** (not style issues — actual shipped breakage,
found while doing the structural work above):
- `appProps` was passing hardcoded no-op stubs (`shopifyStatus: {}`,
  `lastSynced: ""`, `patchMaterial: ()=>{}`, etc.) instead of the real,
  working state/handlers that already existed in `App.tsx`. `lastSynced: ""`
  in particular would have crashed `InventoryView` (`"".toLocaleTimeString()`
  is not a function) if the error boundary hadn't caught it.
- `restockMaterial`/`setRestockMaterial` were real state, never wired into
  `appProps` — `InventoryView` called `setRestockMaterial(mat)` directly,
  which would throw on every restock attempt.
- Dead, unused props (`isRestockModalOpen`, `restockQuantity`, `restockCost`)
  were copy-pasted into all 7 view files' prop destructuring but never used.
- The Discard/Wastage modal (`useWastageActions`) was fully built but
  unreachable: no button called `setDiscardTarget` with a real target, and
  the success path called `toast.success(...)` — a phantom global with zero
  runtime backing that would have thrown `ReferenceError` if ever reached.
  Wired up real triggers in `InventoryView` (materials) and `ProductionView`
  (finished goods), and replaced the phantom `toast` call with the app's real
  `showAlert`.
- `handleDiscardBatch` (discarding an expired production batch) had the same
  problem — destructured in every view, never called. The expired-batches
  notification dropdown had a "View & Discard" button that only navigated to
  a tab and dismissed the alert; it never actually discarded anything. Added
  a real per-batch Discard button.
- Deleted three completely dead files (`src/utils/conversions.ts`,
  `errorHandling.tsx`, `constants.ts`) that were never imported anywhere and,
  in two cases, didn't even export their contents — permanently unreachable.
  Recreated a clean, properly-exported `conversions.ts` and wired `App.tsx`
  to import from it instead of defining `convertAmount`/`UNIT_CONVERSIONS`
  locally.

**Repo hygiene (Phase 2):** see the entry below — removed ~24 one-off
AI-assisted-development patch scripts, a stale duplicate `temp_zip/`
directory, and misc scratch files.

**Known gaps left for follow-up:** see the "Known gaps" section of the main
README.

---

## Repository cleanup (Phase 2 of remediation)

Removed a set of one-off Node scripts that had been left committed on `main`.
These were used during earlier AI-assisted development to patch `src/App.tsx`
and `src/types/index.ts` via string/regex replacement (e.g. adding fields to
the `Order` interface, wiring up the `IngredientSelectorModal` import, adding
missing props like `patchMaterial`, `shopifyStatus`, `odooStatus`, and various
production/wastage-related state). They were scratch tooling, not part of the
running application, and are removed here in favor of editing source files
directly going forward:

`patch_app.cjs`, `patch_app_2.cjs`, `patch_app_3.cjs`, `patch_app_4.cjs`,
`patch_production.cjs`, `fix_appProps.cjs`, `fix_ticks.cjs`, `fix_wastage.cjs`,
`update_app.cjs`, `update_app_correct.cjs`, `update_app_last.cjs`,
`update_app_precise.cjs`, `whack.cjs`, `mop_up.cjs`, `cleanup.cjs`,
`check_end.cjs`, `check_main.cjs`, `check_wrapper.cjs`, `extract_1.cjs`,
`extract_views.cjs`, `create_props.cjs`, `finalize_app.cjs`,
`assemble_views.cjs`.

Also removed: `bakeryapp.zip` and `temp_zip/` (a stale duplicate copy of an
earlier version of `src/`), and leftover scratch files `tmp2.txt` and
`tmp_wastage_ctx.txt`.

None of this affected the application's runtime behavior — these files were
never imported or executed by the app itself.
