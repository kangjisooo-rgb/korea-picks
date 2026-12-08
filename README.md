# Seoul & Busan Picks

A map of recommended places in Seoul and Busan (food, film, shopping, art) for colleagues travelling to Korea.

Live site: https://kangjisooo-rgb.github.io/korea-picks/

## Adding or editing places

Places come from this Google Sheet: https://docs.google.com/spreadsheets/d/1sRSeOhvw2JxcG-W54Y8DS539Ua86Di69TDNIdsyt1fM/edit

Add, change or delete rows there; the site picks up changes on the next page load (Google can take a few minutes).

Columns: `city` (seoul / busan), `category` (food / film / shop / art), `name`, `korean_name` (used for the Naver Map search), `area`, `lat`, `lng` (right-click a place in Google Maps to copy coordinates), `note`, `try`.

The Sheet must stay shared as "Anyone with the link can view". If it can't be loaded, the site falls back to the (empty) backup list in `index.html`.
