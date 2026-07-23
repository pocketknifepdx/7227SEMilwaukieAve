# 7227milwaukie.com

Single-page property listing site for **7227 SE Milwaukie Ave, Portland, OR 97202** — a 1,325 RSF retail/studio storefront for lease in Sellwood-Moreland. Brokered by [Apex Real Estate Partners](https://apexcre.com).

Static HTML/CSS/vanilla JS — no build step. Deploy by uploading the repo contents to any static host.

## Structure

- `index.html` — the whole site (hero, overview, the space, neighborhood, location, contact)
- `css/styles.css` — styles
- `js/main.js` — mobile nav + scroll-spy nav highlighting
- `images/` — photos (extracted from the leasing flyer)
- `7227-SE-Milwaukie-Retail-for-Lease.pdf` — the leasing flyer, linked from the "View Flyer" button

## Replacing images

The gallery images were extracted from the flyer PDF and are modest resolution. To swap in higher-res originals, overwrite the files in `images/` keeping the same filenames:

| File | Shows |
|---|---|
| `hero-storefront.jpg` | Full building exterior, green awning (hero + Open Graph image) |
| `gallery-sales-floor.jpg` | Open sales floor toward the glass line |
| `gallery-interior.jpg` | Open sales floor toward the rear |
| `gallery-private-office.jpg` | Private office with interior display window and sink |
| `gallery-restroom.jpg` | Accessible restroom |
| `gallery-storefront-entrance.jpg` | Street-level suite entrance ("7227" door) |
| `gallery-exterior-mural.jpg` | Exterior mural |
| `neighborhood-antique-row.jpg` | Sellwood antique row |
| `neighborhood-oaks-park.jpg` | Oaks Amusement Park |
| `neighborhood-new-housing.jpg` | New corridor housing (Galaxie) |
| `amenity-map.jpg` | Branded amenity map (Location section) |
