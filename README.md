# HolyArrs look for Jellyfin

A dark Jellyfin theme that matches [HolyArrs](https://github.com/HolyArrs/HolyArrs): glass bars, red accent, rounded posters and the Geist font.
This is an unofficial theme. It is not made or endorsed by HolyArrs or Jellyfin.

![Home page](preview/home.jpg)

| Film page | Phone |
|---|---|
| ![Film page](preview/film.jpg) | <img src="preview/phone.jpg" alt="Home page on a phone" width="240"> |

## Install

1. Open [`jellyfin.css`](jellyfin.css) and copy all of it.
2. In Jellyfin, open **Dashboard > Branding** and paste it into **Custom CSS**.
3. Save and reload the page.
4. If it still looks blue, open **Settings > Display** and set the theme to **Dark**.

To remove it, empty the **Custom CSS** field.

The font is inside the file, so your browser loads nothing from other servers.

## What to expect

- Made for and tested with Jellyfin 12.4 in a Chromium browser, at desktop and phone sizes. Jellyfin 10 is not supported.
- TV layouts keep Jellyfin's own look on purpose.
- The admin dashboard keeps its own look, because Jellyfin does not apply custom CSS there.
- The video player's controls have not been tested.

## Change it

Edit `theme.css`, then run `./build` (Python 3). It joins the font and the theme into `jellyfin.css`. Colours and corner sizes are at the top of `theme.css`, in the `--ha-` values.

## Licences

The theme is under the [MIT licence](LICENSE). The [Geist](https://github.com/vercel/geist-font) font is under the [SIL Open Font License](OFL.txt).
