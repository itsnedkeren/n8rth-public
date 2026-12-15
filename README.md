# n8rth-public

N8RTH look for Alliance Auth's public pages (login and sign-up): aurora background without baked-in logos, N8RTH logo above the box, glass box, WOMP | EVE Online badges at the bottom.

- `templates/public/base.html` replaces Auth's own `public/base.html`
- `static/allianceauth/authentication/img/background.jpg` replaces Auth's background
- `templates/allianceauth/opengraph.html` + `icons.html` give links to the site the N8RTH banner and an aurora-green bar in Discord
- `static/n8rth/public/` holds the logos and the link banner (`og-image.jpg`)

## Install / update on app4

```
cd ~ && (git -C n8rth-public pull || git clone git@github.com:itsnedkeren/n8rth-public.git)
cp -r ~/n8rth-public/static ~/n8rth-public/templates ~/myauth/myauth/
cd ~/myauth && python manage.py collectstatic --noinput
sudo supervisorctl restart myauth:gunicorn
```

After an Alliance Auth upgrade, check the login page: this copy of `public/base.html` doesn't get Auth's changes.

## Rules that bite (the December 2026 review)

- **Text on the green buttons is dark navy** (`#04101c`), never white: white on the gradient was 2.3 to 1 at its green
  end, and 4.5 to 1 is the mark. For `.btn-primary` Bootstrap's own colour variables are set too, so it stays dark
  while hovered and pressed.
- **A link is underlined**, also in the small print: colour alone tells nobody who can't tell the colours apart.
- **A wrong field keeps its red border** on the sign-up page, also while it has the focus: the box's own border rule
  comes after the theme's and must not win over `.is-invalid`.
- **Pictures are WebP at twice the size they are shown, and carry their width and height**, so the page doesn't jump
  when they arrive.
- The page is checked in a real browser at phone and desktop width, on the login page and on the sign-up page with a
  wrong value in it.
