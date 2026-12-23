# Academic Journey Interactive Map

An interactive world map of the institutions and organizations on Xiaoming Zhai's academic journey. Every institution is shown as a pin with a colored name label. A sidebar lists them alphabetically, and you can add pins by searching or by clicking the map.

The whole tool is a single HTML file. It has no build step, server or database.

For how to use it, see the [User Manual](USER_MANUAL.md).

## Quick start

- **Open it on your computer:** double-click `index.html`, or open it in any modern browser. It needs an internet connection to load the map tiles and libraries.
- **Publish it on the web:** turn on GitHub Pages for this repository (Settings → Pages → Deploy from branch `main`, folder `/root`). The map will then be at `https://<username>.github.io/Academic-Journey-Interactive-Map/`.

## Repository structure

```
Academic-Journey-Interactive-Map/
├── index.html        # The whole app: markup, styles, data and JavaScript
├── README.md         # This file
└── USER_MANUAL.md    # Step-by-step guide for users
```

### Inside `index.html`

| Section | What it holds |
|---|---|
| `<head>` | CDN links to the libraries and a small `<style>` block for the name labels, scrollbar, popups and loading spinner |
| Sidebar | The title, the count tile, **Fit View**, **Analyze My Journey**, **Hide Names**, the search box and the institution list |
| Map area | The Leaflet map, the mobile header and the notification toast |
| Add Location modal | The form that opens when you click the map |
| AI Results modal | The panel that shows AI-generated text |
| `<script>` | The `universities` data array, followed by all the app logic |

### Data format

The institutions are stored in the `universities` array near the top of the `<script>` block:

```js
{ id: 1, name: "University of Tennessee", lat: 35.9544, lng: -83.9295, note: "Knoxville, TN" },
```

| Field | Meaning |
|---|---|
| `id` | A unique number. It also sets the color of the dot and its label (`id % 11` picks one of 11 colors). |
| `name` | The name shown on the label, in the popup and in the sidebar |
| `lat`, `lng` | Latitude and longitude in decimal degrees |
| `note` | The location or note shown under the name |

The current list has **88 entries**, grouped as follows:

| Group | Count |
|---|---|
| United States | 44 |
| China, Hong Kong, Macau and Taiwan | 15 |
| Ghana | 4 |
| Germany | 5 |
| Other countries | 20 |

### Main functions

| Function | Purpose |
|---|---|
| `initMap()` | Creates the map, adds the OpenStreetMap tiles and pins, and opens the Add form on a map click |
| `addMarkerToMap(uni)` | Adds one pin with its popup and colored name label |
| `renderList()` / `updateCount()` | Redraw the sidebar list and the count |
| `searchAndAdd()` | Finds a place by name with the Nominatim API and adds a pin |
| `handleFormSubmit()` | Adds a pin where the map was clicked |
| `removeUniversity(id)` | Removes a pin and its list entry |
| `flyToLocation(id)` | Zooms to a pin and opens its popup |
| `fitBoundsToMarkers()` | Zooms out to show every pin |
| `toggleLabels()` | Shows or hides the name labels |
| `layoutLabels()` | Runs after every move or zoom. Puts every name beside its dot when there is room; otherwise in the nearest free space, linked to the dot by a colored line. Labels never overlap each other or cover another dot. |
| `setLabelActive()` | Highlights a dot, its name and its line together when either is hovered |
| `callGemini()`, `getUniInsights()`, `analyzeJourney()` | The optional AI features (Google Gemini) |

## Dependencies

All libraries load from CDNs, so nothing needs to be installed.

| Library | Used for |
|---|---|
| [Leaflet 1.9.4](https://leafletjs.com/) | The interactive map |
| [OpenStreetMap](https://www.openstreetmap.org/) tiles | The base map |
| [Nominatim](https://nominatim.org/) | Turning a searched name into coordinates |
| [Tailwind CSS](https://tailwindcss.com/) (Play CDN) | Styling |
| [Font Awesome 6.4](https://fontawesome.com/) | Icons |
| [Marked](https://marked.js.org/) | Displaying the AI's Markdown output |
| Google Fonts (Inter) | Typeface |
| Google Gemini API (optional) | The AI Insights and Analyze My Journey features |

## Essential notes

- **Changes made in the browser are not saved.** Pins you add or remove in the page disappear when you reload it. To change the map permanently, edit the `universities` array in `index.html` and commit the change. See "Permanently updating the list" in the [User Manual](USER_MANUAL.md).
- **The AI features need an API key.** `apiKey` is empty in the code: it appears twice, once at the top of the script and once inside `callGemini()`. Without a key, the AI buttons show "Sorry, I couldn't reach the AI at the moment." To turn the features on, you need a Gemini API key. Never commit a real key to a public repository, because anyone who reads it can use your key.
- **Phone screens show only the map.** On screens narrower than 768 px the sidebar is hidden, so search, the list and the AI buttons are not available there. You can still view the map, open pins and add pins by tapping the map.
- **Some coordinates are approximate.** A few organizations without a single campus are pinned at their city center: FACET Innovations, The Learning Partnership, Digital Promise and the University of Arizona Global Campus (online, pinned at Chandler, AZ).
- **The count is labeled "Visited".** It counts every entry on the map.
