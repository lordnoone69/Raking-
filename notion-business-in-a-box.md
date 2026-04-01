# Business-in-a-Box: Notion Template Blueprint

> For small food business owners on Swiggy / Zomato / Blinkit
> Mobile-first. No jargon. Built for speed.

---

## PAGE STRUCTURE (Mobile-First Layout)

The main page uses a **single-column layout** (no side-by-side columns — they break on mobile). Each section is a full-width block with a big emoji header so it's easy to tap and scroll.

```
PAGE: Business-in-a-Box
|
|-- Callout Block: Welcome message + today's date
|
|-- SECTION 1: Daily Wins
|-- SECTION 2: Review AI Responder
|-- SECTION 3: Inventory Alerts
|
|-- Divider
|-- LINKED DATABASE: Quick-Commerce Task Tracker
```

---

## SECTION 1: Daily Wins

**Purpose:** A quick morning dashboard. Open it, see what matters today, close it.

### Layout (top to bottom):

| Block Type         | Content                                                                 |
|--------------------|-------------------------------------------------------------------------|
| Heading 2          | "Today's Wins"                                                          |
| Callout (yellow)   | "Aaj ka goal: ___" (editable — owner types their 1 focus for the day)   |
| Linked DB — Table  | **Today's Orders** — filtered to today's date, sorted by prep time      |
| Linked DB — Board  | **Platform Tasks** — Kanban: To Do / Doing / Done, grouped by platform  |
| Toggle Block       | "Yesterday's Summary" — auto-filled or manually entered                 |

### Tip for mobile:
- Keep the Kanban board at max 3 columns. More than that requires horizontal scrolling on phones.
- Use the "Wrap cells" option in table views so nothing gets cut off.

---

## SECTION 2: Review AI Responder

**Purpose:** Owner gets a new review (good or bad), taps a button, gets a ready-to-post reply.

### Layout:

| Block Type         | Content                                                                 |
|--------------------|-------------------------------------------------------------------------|
| Heading 2          | "Reply to Reviews"                                                      |
| Callout (blue)     | "Paste the customer review below, tap the button, get your reply."      |
| Text Block         | Placeholder: "Paste review here..."                                     |
| Notion AI Button 1 | **"Draft a Friendly Reply"** (see prompt below)                         |
| Notion AI Button 2 | **"Draft a Sorry + Fix Reply"** (see prompt below)                      |
| Notion AI Button 3 | **"Draft a Thank You + Upsell Reply"** (see prompt below)              |
| Toggle Block       | "Tips for better replies" — short dos and don'ts                        |

---

### EXACT NOTION AI PROMPTS TO EMBED

Copy-paste these into the Notion AI "Button" block's prompt field.

---

#### Button 1: "Draft a Friendly Reply"

```
You are a friendly bakery/kitchen owner replying to a customer review on Swiggy or Zomato.

Rules:
- Write in simple English or Hinglish (mix of Hindi and English). Keep it warm.
- Keep the reply under 40 words.
- Thank the customer by feeling, not by name (e.g., "So glad you enjoyed it!").
- Mention one specific item if the review talks about a dish (e.g., "Our paneer puff is made fresh every morning!").
- End with an invitation to try something else next time.
- Naturally include 1-2 words people search for on Zomato/Swiggy (like "fresh," "homemade," "best in area," the dish name, or your cuisine type).

Customer review:
{{paste review here or reference the text block above}}

Write the reply now.
```

---

#### Button 2: "Draft a Sorry + Fix Reply"

```
You are a bakery/kitchen owner replying to a negative or mixed customer review on Swiggy or Zomato.

Rules:
- Sound like a real person, not a company. Be genuinely sorry.
- Keep it under 50 words.
- Don't make excuses. Acknowledge what went wrong.
- Say what you'll do to fix it (e.g., "We've spoken to our packing team" or "We're adjusting the recipe").
- End with a hopeful line like "Give us one more chance — we'll make it right."
- Include 1 searchable keyword naturally (the dish name, "fresh," "homemade," cuisine type).
- Use simple English or Hinglish.

Customer review:
{{paste review here or reference the text block above}}

Write the reply now.
```

---

#### Button 3: "Draft a Thank You + Upsell Reply"

```
You are a bakery/kitchen owner replying to a positive customer review on Swiggy or Zomato. Your goal is to thank them AND mention another item they should try.

Rules:
- Keep it under 45 words. Warm and personal tone.
- Thank them for the specific thing they liked.
- Suggest ONE other popular item from your menu naturally (e.g., "Next time, try our chocolate truffle cake — it's our weekend bestseller!").
- Include 1-2 search-friendly keywords naturally (dish names, "best," "fresh," "homemade," area name, cuisine type).
- Use simple English or Hinglish.

Customer review:
{{paste review here or reference the text block above}}

Popular items to suggest (edit this list for your menu):
- Chocolate truffle cake
- Paneer puff
- Veg loaded pizza
- Fresh cream roll
- Masala chai cookies

Write the reply now.
```

---

## SECTION 3: Inventory Alerts

**Purpose:** Quick view of what's running low so you don't go out-of-stock during peak hours.

### Layout:

| Block Type            | Content                                                              |
|-----------------------|----------------------------------------------------------------------|
| Heading 2             | "Stock Check"                                                        |
| Callout (red)         | "Red = less than 20% left. Yellow = less than 50%. Update daily."    |
| Linked DB — Gallery   | **Inventory Database** — filtered to show only items below 50% stock |
| Button Block          | "Mark All as Restocked" — resets stock % to 100                      |
| Toggle Block          | "Weekly Stock Log" — manual notes on what ran out and when           |

### Inventory Database Columns:

| Column Name       | Type          | Purpose                                          |
|-------------------|---------------|--------------------------------------------------|
| Item Name         | Title         | e.g., "Maida," "Paneer," "Chocolate chips"       |
| Category          | Select        | Options: Dry Goods, Dairy, Vegetables, Packaging  |
| Platform          | Multi-select  | Swiggy, Zomato, Blinkit                          |
| Stock Level (%)   | Number        | 0–100. Color-code with conditional formatting     |
| Reorder Point     | Number        | Below this % = time to buy more                   |
| Status            | Formula       | Auto: "Low" if Stock < Reorder Point, else "OK"  |
| Last Restocked    | Date          | When you last bought this item                    |
| Supplier          | Text          | "Arun Dairy" or "Metro Cash & Carry"             |
| Notes             | Text          | "Only available on Tuesdays" etc.                |

**Formula for Status column:**
```
if(prop("Stock Level (%)") < prop("Reorder Point"), "LOW", "OK")
```

---

## QUICK-COMMERCE TASK TRACKER DATABASE

This is the main operational database. Every item you sell, tracked by platform.

### Database Columns:

| Column Name           | Type          | Purpose                                                        |
|-----------------------|---------------|----------------------------------------------------------------|
| Task / Item Name      | Title         | e.g., "Paneer Puff," "Update Zomato menu photo"               |
| Platform              | Select        | Swiggy / Zomato / Blinkit                                      |
| Task Type             | Select        | Options: Prep, Listing Update, Stock Check, Packaging, Promo   |
| Prep Time (mins)      | Number        | How many minutes this task takes (e.g., 15, 30, 45)            |
| Prep Status           | Status        | Not Started / In Progress / Done                               |
| Item Availability     | Checkbox      | Checked = available to sell right now                           |
| Available From        | Date + Time   | When this item goes live (e.g., 11:00 AM for lunch items)      |
| Available Until       | Date + Time   | When to mark as unavailable (e.g., 3:00 PM)                    |
| Priority              | Select        | High / Medium / Low                                            |
| Assigned To           | Person        | Who's handling this task today                                  |
| Batch Size            | Number        | How many units to prep (e.g., 50 puffs, 20 biryanis)          |
| Actual Time (mins)    | Number        | Filled after task — helps you plan better tomorrow              |
| Time Difference       | Formula       | `Actual - Prep Time` — shows if you're faster or slower        |
| Daily Slot            | Select        | Morning Prep / Lunch Rush / Evening Prep / Late Night          |
| Notes                 | Text          | "Double order on weekends," "Blinkit needs smaller packing"    |
| Last Updated          | Last edited time | Auto-fills                                                  |

**Formula for Time Difference:**
```
if(
  and(not(empty(prop("Actual Time (mins)"))), not(empty(prop("Prep Time (mins)")))),
  prop("Actual Time (mins)") - prop("Prep Time (mins)"),
  0
)
```

### Recommended Views:

| View Name             | Type    | Filter / Sort                                                  |
|-----------------------|---------|----------------------------------------------------------------|
| Today's Prep List     | Table   | Filter: Prep Status != Done. Sort: Priority (High first)       |
| By Platform           | Board   | Group by: Platform. Good for checking each app separately      |
| Slow Items            | Table   | Filter: Time Difference > 5. Find items that take too long     |
| Availability Calendar | Calendar| By "Available From" date. See what's live and when             |
| Morning Checklist     | List    | Filter: Daily Slot = "Morning Prep", Prep Status = Not Started |

---

## HOW TO SET THIS UP IN NOTION (Step by Step)

1. **Create a new page** called "Business-in-a-Box"
2. **Set the page to full width** (click ... menu > Full width)
3. **Add each section top-to-bottom** — no columns, just stack them
4. **Create the 2 databases** (Inventory + Task Tracker) as full-page databases, then link them into the main page using "Linked view of database"
5. **For AI Buttons:** Click `/` > search "Button" > add a button > choose "Notion AI" as the action > paste the prompts above
6. **Add a page icon:** Use a shopping bag or fire emoji
7. **Mobile test:** Open the page on your phone. If anything needs horizontal scrolling, simplify it.

---

## DESIGN NOTES

- **Font size:** Use Heading 2 for sections (Heading 1 is too big on mobile)
- **Callout blocks** with colored backgrounds act as visual dividers on mobile
- **No toggle-heavy layouts** — on mobile, too many toggles feel clunky. Use them only for "extra info" sections
- **Emoji as icons** in database Select options (e.g., "Swiggy" = orange circle, "Zomato" = red circle, "Blinkit" = yellow circle) — makes scanning faster
