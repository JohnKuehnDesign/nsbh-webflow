# "Beefs near here" links

A link that opens the Beef Map already searched, so readers land on the shops around a
place and pick one. Paste it anywhere a link goes: an event in the rich text, a post, an
email, social.

All links start with `https://www.northshorebeefhub.com/beef-country-map` and add one
of the endings below. The page scrolls down to the map and shows a count, such as
"6 shops within 10 mi of Rockport."

## Which one to use

| You want | Add | Example |
|---|---|---|
| Shops around a town, beach or address | `?near=` and the place | `/beef-country-map?near=Rockport` |
| The same, closer or wider | `&r=` and 5, 10, 25, 50 or 100 miles | `/beef-country-map?near=Rockport&r=5` |
| A whole region | `?region=` and the region | `/beef-country-map?region=cape-ann` |
| Shops around a Things to Do place | `?place=` and its slug | `/beef-country-map?place=topsfield-fair` |
| One shop, with its card open | `?shop=` and its slug or name | `/beef-country-map?shop=110-roast-beef-haverhill` |

**`?near=`** works like typing in the map's search box:

- A town that has shops (Beverly, Newburyport) zooms to its shops: "8 shops in Beverly."
- A town without shops (Rockport), a beach or a street address shows every shop within
  10 miles: "6 shops within 10 mi of Rockport."
- A region name (Cape Ann), a shop's full name or a shop's slug works too.
- Spaces are fine: `?near=Salisbury Beach`. Massachusetts is assumed. For another state,
  add it: `?near=Hampton, NH`.

**`?region=`** takes one of: `greater-boston`, `north-shore`, `cape-ann`, `seacoast`,
`merrimack-valley`.

**`?place=`** takes the slug of a Things to Do page, the last part of its address:
`/destinations/topsfield-fair` gives `topsfield-fair`. It measures from the place's exact
spot on the map, with no lookup. Each Things to Do page already has a "Beefs near here"
button that does this, so you don't need to write these by hand.

**`?shop=`** opens one shop's card on the map. Use its slug from the CMS
(`110-roast-beef-haverhill`) or its full name, spaces and all (`?shop=110 Roast Beef`).
A few names belong to more than one shop, such as Kelly's Roast Beef. Those need the
slug, or the CMS Name with the town in brackets (`?shop=Kelly's Roast Beef (Revere)`).

## Built in

- **Things to Do pages:** "Beefs near here" button under Plan your visit.
- **Town pages with no shops yet:** the "Open the Beef Map" button opens the map on the
  shops around that town.

## If a link doesn't look right

- No count, or "No match": check the spelling, or add the state (`?near=Rockport, MA`).
- A town opens on the wrong place: add the state or a nearby landmark.
- The map opens on everything: the slug or region name doesn't match. Copy it from the
  page address.
- A `?shop=` link opens no card: the name is misspelled or shared by two shops. Use the
  slug.
