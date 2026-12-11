# DronaAIm Android app: UI concepts

These are five design directions for the native DronaAIm Android app, which will be built in **Kotlin with Jetpack Compose**. Each concept shows three key screens. The team picks one direction, or a mix of several, before the build starts.

**All data in these mockups is demo data.** Fleet names, drivers, plates and numbers are made up. No customer data appears here.

## Files

| File | What it is |
|---|---|
| `DronaAim_ui-concepts_compare.html` | All five concepts side by side, with notes and a comparison table. Open it in any browser. |
| `images/DronaAim_ui-concept-1_midnight-pro.png` | Concept 1: dark, premium command centre |
| `images/DronaAim_ui-concept-2_clean-daylight.png` | Concept 2: light fintech style (like Google Pay or Revolut) |
| `images/DronaAim_ui-concept-2b_clean-daylight-portal-colours.png` | Concept 2B: the Concept 2 layout in the DronaAIm web portal's own colours and logo (navy #003350, green #82D760, page #F3F4F6, the portal's risk, alert and event colours, Poppins + Inter) |
| `images/DronaAim_ui-concept-3_live-ops-map.png` | Concept 3: map-first live tracking (like Uber or Swiggy) |
| `images/DronaAim_ui-concept-4_material-you-bento.png` | Concept 4: native Android Material 3 bento grid |
| `images/DronaAim_ui-concept-5_vibrant-story.png` | Concept 5: colourful consumer style with stories, leaderboard and the Drona AI assistant |

To render one concept on its own, open the HTML with `?only=a`, `b`, `f` (Concept 2B), `c`, `d` or `e` at the end of the address.

## Recommendation (to be confirmed)

- **Base:** Concept 4, Material You Bento. It is what Compose does natively, so it is the fastest to build and feels most at home on Android.
- **Dark theme:** Concept 1, Midnight Pro.
- **Fleet manager Live Map:** the map and bottom sheet from Concept 3.

The final choice belongs to Rushikesh.
