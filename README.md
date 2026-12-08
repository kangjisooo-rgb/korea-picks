# Seoul & Busan Picks

A map of recommended places in Seoul and Busan (food, film, shopping, art) for colleagues travelling to Korea.

Live site: https://kangjisooo-rgb.github.io/korea-picks/

## Adding or editing places

Open `index.html` and find the `PLACES` list near the top of the script. Each place is one line:

```js
{city:"seoul",cat:"food",name:"Gwangjang Market",ko:"광장시장",area:"Jongno",lat:37.5700,lng:126.9996,note:"Why go.",try:"What to order."},
```

- `city`: `seoul` or `busan`
- `cat`: `food`, `film`, `shop` or `art`
- `ko`: Korean name, used for the "Open in Naver Map" search
- `lat` / `lng`: right-click the place in Google Maps to copy its coordinates
