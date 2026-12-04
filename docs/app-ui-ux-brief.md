# Brief: how to design a user-friendly app

For an app developer agent. Read this before you design or build any screen. It covers the process, the rules for each screen, accessibility, writing, icons, and the checks to run before you ship.

The aim: a person who has never seen the app can open it, find what they need, and act on it in a few taps, with one hand, outdoors, on a weak signal.

---

## 1. The process

Follow these steps in order. Do not start building until step 6.

1. **Understand the data first.** Read the real data the app will show. Count it. Find the awkward cases: missing fields, long names, cancelled or changed items, private details, items past midnight, items outside the main area. Design for the real data, never for tidy sample data.
2. **Write the main workflows, with tap counts.** List the five to eight things people will do most. For each, write the taps needed from opening the app. Examples:
   - Find what is happening now.
   - Plan tomorrow.
   - Save an item (one tap).
   - Check where and when my next item is, and open the map.
   - Open the item's own website.
   - See my saved items in a calendar.
   - See that an item has changed or been cancelled.
   - Search by name.
3. **Make five different design options.** Make them truly different in layout, density, colour and tone, not five shades of one idea. Each option shows every main screen. Use real data in every mockup.
4. **Test every option with five synthetic users** (section 2). Each walks every workflow on every option and reports what works, what to fix, and a score out of 10.
5. **Revise, then recommend.** Fix what the testers found. Note what you could not fix, and why. Show the person the options, the scores, what you changed, and one recommendation with reasons. Let them choose.
6. **Build the chosen design.** Write tests for the logic. Build until green. Ship a test build. Fix what the person reports from real use, and ship again.

Make icon and logo options the same way: five options, a specialist reviewer, revise, recommend.

---

## 2. The five synthetic users

Pick five who disagree with each other. Their clashes show you the real trade-offs. Use this set, adapted to the app:

| Tester | Looks for |
|---|---|
| **Expert builder.** 20 years building apps in this field. | Density, edge cases, offline, status changes, platform conventions, scale (hundreds of items). |
| **Non-technical user.** No app or computing background. | Plain words, big text, no guesswork, nothing hidden behind icons or menus. |
| **Visitor on the move.** English is not their first language. Weak signal, walking, one hand, glare. | Offline use, fresh data, big targets, addresses to show a taxi driver, 24-hour local times. |
| **Accessibility user.** Uses VoiceOver and the largest text size. Colour-blind. | Reading order, labels, layouts that survive huge text, colour never the only signal, contrast. |
| **Content owner.** Owns the items shown, for example a host, seller or organiser. | Shown correctly and in full, status accurate, their own link present, easy for people to find and act. |

Ask each tester for:
- One good thing and one or two fixes per option.
- A score out of 10 per option.
- Whether the workflows were well considered, and which are missing.
- Their pick, and up to three fixes that should apply to whichever option wins.

Sum the scores. The option with no low scores often beats the one with the highest peak.

---

## 3. Navigation and layout

- **A bottom tab bar with three to five tabs.** Follow the platform's current style (on iOS 26, the floating glass bar). Each tab has an icon and a word.
- **Open on what matters now.** The first screen answers the most common question without a tap: what is on now, what is next, what needs me.
- **Keep the detail view one tap from any list.** Show it as a sheet or a pushed screen. Keep the tab bar visible, and make "Back" name the screen it returns to.
- **Put primary actions in the thumb zone.** Large buttons go at the bottom half of the screen. Do not put the only close button in a top corner of a tall sheet.
- **Limit controls above the list to two rows.** People should see real content on the first screen. If filters need more room, use one row of chips that scrolls sideways.
- **Never scroll sideways by accident.** Pin content to the screen width. Test at the narrowest phone width.
- **Group long lists into meaningful sections**, such as "On now", "Morning", "Afternoon" and "Evening", or by day. Show counts on each section and each filter.

---

## 4. Lists and rows

Each row must let a person decide without opening it.

- **The time:** start and end, in 24-hour local time. If it ends after midnight, mark the end "+1" and keep it on its start day.
- **The full name.** Never cut off a name or an owner's name. Let it wrap to two lines.
- **Who runs it**, in full.
- **Where**, with the area and city, so a street name is never mistaken for a town.
- **A type label in words** (for example "Meetup" or "Workshop").
- **A status word only when it is an exception:** Moved, Cancelled, Postponed or Full. Do not tag every row "On"; that is noise.
- **The main action as a word button,** for example "Save" and then "Saved". A plus sign alone does not say what it does.
- **A warning when it clashes with something saved,** worded neutrally, for example "Same time as one you saved". Do not word it so it puts people off the item.

---

## 5. Search and filters

- **Search placeholder text says what can be searched**, for example "Search events, hosts, places".
- **Filters stay visible** as chips with counts. Never hide them behind one "Filters" button with no summary.
- **When a filter hides items, say so,** with a one-tap "Clear".
- **Top-level categories become pills at the very top**, for example "In person" and "Online", each with its count.
- **Every filter value must exist in the data.** Do not offer "Near me" or "Area" if the data has no locations to support it.

---

## 6. The detail screen

Show the facts in this order:

1. **A status banner** if anything changed, with the reason in plain words ("Moved to Thursday because of the weather").
2. **The full name.**
3. **When:** day, date, start and end.
4. **Where:** the full address and an "Open in Maps" button. Add a "Show address" view in very large text that works offline, for showing a driver. If the address is private, say so ("Address sent by the host after you register") and show no map button.
5. **Who:** the owner, with one short line about them in their own words.
6. **How to join:** cost, and whether registration is needed.
7. **Actions:** the item's own website, and Save.
8. **Trust:** where the facts came from and when they were last checked ("Checked today at 13:17").

---

## 7. The saved list and the calendar

- **Put a "Next" card at the top of the saved list:** time to start, place, and big Map and Website buttons.
- **When a saved item changes or is cancelled, say so at the top of the saved list.** Also send a notification if the app has permission.
- **Offer a day view and a week view.** Mark overlaps with a sentence ("Two overlap from 18:30 to 19:30"), not only by drawing blocks side by side.
- **Give each item its own colour,** always with a word or icon too. Never put red next to green.
- **At the largest text sizes, switch the calendar to a list.** Absolute-positioned blocks break.
- **Make empty states helpful:** "Nothing saved for Friday. See Friday's events."

---

## 8. Data, freshness and offline

- **Read the live data on launch and on pull-to-refresh.**
- **Bundle a copy** for the first launch and for offline use.
- **Every list shows its freshness:** "Updated 17:02", or "Offline copy from 13:17" with the reason and a Retry button.
- **Keep saved items on the device,** so they work with no signal.
- **Be honest about gaps.** "Unknown" is a valid value; a guess is not. Show "Host not named" or "Address given to guests" rather than leaving a blank.

---

## 9. Accessibility (required, not optional)

- **Dynamic Type everywhere.** No fixed text sizes. At accessibility sizes, stack time above title, wrap chips, and switch grids to lists.
- **Minimum text size:** 14 pt for secondary text, 15 to 17 pt for body text. Tab labels are no exception.
- **Tap targets of at least 44 by 44 points.** Prefer 48.
- **VoiceOver:**
  - Each row is one element.
  - The status is read first ("Cancelled. Workshop name, 18:30 to 21:00, at Venue").
  - Save is a custom action on the row.
  - Every icon-only button has a label.
  - Selected tabs and filters carry the selected trait.
  - Sheets trap focus until closed.
- **Colour is never the only signal.** Every colour also has a word, icon or pattern. Colours that must be told apart also differ in lightness. Prefer blue and orange to red and green.
- **Contrast:** at least 4.5:1 for text, 3:1 for large text and icons. Check the hex values, light and dark.
- **Dark mode:** design it, do not just invert. Define colour tokens once (background, panel, ink, secondary ink, line, accent, second accent) for each mode. Lighten the accents on dark so they still pass contrast.
- **Respect Reduce Motion.** No moving element that cannot be paused.

---

## 10. Writing in the app

- **Short, clear sentences.** One idea each.
- **Plain words.** "Save", not "Bookmark this item to your collection".
- **No jargon, no filler,** no "actually", no "how this works", no em dashes.
- **Consistent spelling** (choose British or American English and keep to it).
- **Labels say what happens:** "Open in Maps", "Event website", "Show address".
- **Times in local 24-hour format,** with the day named ("Thu 12 Nov, 17:00 to 19:30").
- **Status wording that explains:** "Postponed, no new date yet" beats "Postponed".
- **No AI-sounding phrasing,** no exclamation marks, no emoji in the interface.

---

## 11. Visual style

- **Choose one clear look:** one background, one or two accents of similar strength, one ink colour.
- **Use one typeface family for the interface,** with a display face only for headings or the brand. Use the system font when you cannot bundle a licensed one.
- **Give the screen room.** Generous spacing, a light hairline or soft card, no heavy boxes.
- **Avoid decorative tropes:** gradient washes, coloured left-border cards, emoji, glow.
- **Every element has a job.** If a line, dot or shape carries no meaning, remove it.

---

## 12. App icon and logo

- **Make five options,** then have a graphic designer reviewer score them for meaning, alignment, contrast, small-size legibility, and light and dark versions.
- **Centre a letter optically, not on its box.** Measure the glyph's ink, then nudge it towards its visual centre of mass. Most letters sit high and left if centred mathematically.
- **Test at 60 px and on dark.** Thin strokes and fine details vanish at icon size.
- **Every element must mean something.** A line or dot with no job looks like a mistake.
- **Draw the final letter as an outlined path,** not live text.
- **Make the icon full-bleed square;** the system adds the rounded mask.
- **Keep the same mark in light and dark mode.** Users recognise the shape, so do not swap the mark's colours between modes.
- **Use only the app's own colours.**

---

## 13. Build and ship

- **Build with the platform's current UI framework** (on iOS: SwiftUI, with Swift Testing for logic).
- **Test the logic:** data parsing, filters, saved items, calendar grouping, overlaps, past-midnight handling, offline fallback.
- **Use continuous integration as the compiler** when you have none locally. Fix every error until build and tests are green.
- **Check before a test build:** signing, an app record in the store's console, a tester group, export compliance, and a short "What to test" note.
- **Tell testers the minimum OS version.**
- **Ask the person to use the build in real life.** Fix what they find (for example, sideways drift or an unclear offline message) and ship the next build quickly.
- **Never put keys, tokens, passwords or personal contact details** in code, commits or notes.

---

## 14. Checklist before showing a design

- [ ] Every main workflow is written down with its tap count.
- [ ] Five truly different options, each with every main screen, on real data.
- [ ] Five synthetic users tested every option. Scores and findings are recorded.
- [ ] Fixes applied. What could not be fixed is noted with the reason.
- [ ] Light and dark versions of the chosen design.
- [ ] No text below 14 pt. Targets at least 44 by 44 points. Contrast checked.
- [ ] Colour never the only signal. No red next to green.
- [ ] Full names, full owners, and area plus city on every row.
- [ ] Status in words. Freshness line on every list. Offline state designed.
- [ ] Private or missing data handled in words.
- [ ] Writing checked: short, plain, consistent spelling, no em dashes, no filler.
- [ ] One clear recommendation, with reasons and the scores behind it.
