# BIGGEST MEN'S WEAR — Branches page

This package contains the branch cards and standalone preview for the `/en/branches/` route.

## Branch location behavior
- The full address text is clickable and opens the exact Google Maps location saved on the original branches page.
- The location-pin icon opens the same link as the address.
- The original `maps.app.goo.gl` links are reused; generic address searches are not generated.
- The phone icons and phone actions are omitted.
- The Imbaba branch is removed. The page contains the remaining eight branches.

## Files
- `preview.html` — open in a browser to preview the page.
- `page.tsx` — Next.js App Router page component.
- `branches.css` — scoped styles for the page.

## Add to a Next.js App Router project
1. Copy `page.tsx` and `branches.css` into the route folder used for `/en/branches/`.
2. Keep the existing site layout so its header and footer remain in place.
3. Confirm that the stylesheet import path matches the location of `branches.css`.
