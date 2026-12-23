# User Manual: Academic Journey Interactive Map

This guide explains how to view, explore and update the map. For technical details, see the [README](README.md).

## 1. Opening the map

1. Open `index.html` in a web browser (Chrome, Edge, Firefox or Safari), or go to the published GitHub Pages link.
2. Wait a moment. The map loads and automatically zooms out to show every pin.

You need an internet connection, because the map tiles and libraries load online.

## 2. The screen at a glance

```
┌──────────────────────┬─────────────────────────────────────────┐
│ Academic Map         │                                         │
│ ┌────────┬─────────┐ │                                         │
│ │  88    │ Fit View│ │              World map with             │
│ │Visited │         │ │       pins and colored name labels      │
│ └────────┴─────────┘ │                                         │
│ [Analyze My Journey] │                                         │
│ [Hide Names]         │                                         │
│ [Search to Add][ADD] │                                         │
│ ──────────────────── │                                         │
│ Institution list     │                                         │
│ (A to Z, scrolls)    │                                         │
└──────────────────────┴─────────────────────────────────────────┘
```

| Part | What it does |
|---|---|
| **Count tile ("Visited")** | Shows how many institutions are on the map |
| **Fit View** | Zooms out so every pin is visible |
| **Analyze My Journey** | Asks the AI for a summary of the whole list (needs setup; see section 6) |
| **Hide Names / Show Names on Map** | Turns the colored name labels on or off |
| **Search to Add** | Adds a new pin by name |
| **Institution list** | All institutions in alphabetical order. Click one to jump to it. |
| **Map** | Each institution is a colored dot with a name label in the same color. Drag to move and scroll to zoom. Click a dot for details. |

## 3. Exploring the map

- **Move around:** drag the map, or use the arrow keys.
- **Zoom:** scroll the mouse wheel, use the **+ / −** buttons in the top-left corner, or pinch on a trackpad or phone.
- **Find an institution:** scroll the sidebar list and click its name. The map flies to it and opens its popup.
- **See details:** click any pin. The popup shows the name, the location and two buttons: **✨ AI Insights** and **Remove**.
- **See everything again:** click **Fit View**.
- **Every name is always shown, and names never overlap.** When there's room, a name sits right beside its dot. In crowded areas it moves to the nearest free space, and a thin line in the same color links it to its dot.
- **Matching a name to its dot:** hover over a dot or a name. The dot grows, and the name and its line are highlighted. Clicking a name opens that institution's popup.
- **Crowded views:** the whole-world view has many connecting lines, because dozens of US institutions sit close together. Zoom in on a region for a cleaner view: most names then sit right beside their dots.
- **Long names** wrap onto two lines.
- **Hide all names:** click **Hide Names** to show only the dots.

## 4. Adding an institution

Pins added in the browser are **temporary**: they disappear when you reload the page. To add one permanently, see section 7.

### Option A: search by name

1. Type a name in the **Search to Add** box, for example `Yale University`.
2. Press **Enter** or click **ADD**.
3. The map flies to the new pin, and a message reads "Location found & added!"

The pin uses exactly the name you typed. If the message says "Location not found", try the full official name or add the city, such as `Pusan National University Busan`.

### Option B: click the map

1. Zoom in to the exact spot.
2. Click the map. The **Add University** form opens.
3. Type the **University Name** (required) and, if you like, a **Year / Note** such as `Visiting scholar, 2023`.
4. Click **Add Pin**, or **Cancel** to close the form.

Clicking anywhere on the map opens this form. If you opened it by accident, click **Cancel** or the **×**.

## 5. Removing an institution

- **From the map:** click the pin and choose **Remove**.
- **From the list:** hover over the item in the sidebar and click the **×** that appears on the right.

There is no undo. A removed pin comes back when you reload the page, as long as it is in the saved list.

## 6. AI features (optional)

| Feature | Where | What you get |
|---|---|---|
| **✨ AI Insights** | In a pin's popup | Three facts about that institution, plus a well-known alum or research breakthrough |
| **Analyze My Journey** | In the sidebar | A summary of the whole list, common themes and three suggested places to visit next |

These features use Google Gemini and **only work when an API key has been added** to `index.html`. Without a key you will see "Sorry, I couldn't reach the AI at the moment." AI answers can contain mistakes, so check facts before you reuse them.

## 7. Permanently updating the list

The saved list is the `universities` array in `index.html`.

1. Open `index.html` in a text editor such as VS Code.
2. Find the line `let universities = [`.
3. To **add** an institution, copy an existing line, paste it before the closing `];` and change the values:
   ```js
   { id: 93, name: "Yale University", lat: 41.3163, lng: -72.9223, note: "New Haven, CT" },
   ```
   - Give it a new `id` that no other line uses. The `id` also picks the label color.
   - To get the coordinates, right-click the place in Google Maps and click the numbers at the top of the menu to copy them. The first number is `lat` and the second is `lng`.
   - Every line ends with a comma except the last one.
   - Keep the double quotes around text values.
4. To **remove** an institution, delete its line. Make sure the line just before `];` has no comma at the end.
5. To **rename** an institution, change its `name` or `note`.
6. Save the file, then reload the page to check the result.
7. Commit and push the change to GitHub so that the published map updates.

## 8. Using the map on a phone

On small screens only the map is shown, and a header displays the institution count. You can move, zoom, tap pins and add pins by tapping the map. Search, the list, Fit View and the AI buttons are available only on wider screens, so use a tablet in landscape or a computer for those.

## 9. Troubleshooting

| Problem | What to do |
|---|---|
| The map is blank or gray | Check your internet connection and reload the page. |
| My added pins disappeared | Pins added in the browser are not saved. Add them to `index.html` (section 7). |
| The page shows no pins after I edited the file | There is probably a typo, such as a missing comma or quote. Check the lines you changed. |
| A pin is in the wrong place | Correct its `lat` and `lng` in `index.html`. Make sure they aren't swapped. |
| A search finds the wrong place | Add the city or country to the search, or use the map-click method instead. |
| The AI buttons show an error | No API key has been set up (section 6). |
| The world view has many crossing lines | Zoom in on a region; names move beside their dots. Hover over a name to highlight its line. |
