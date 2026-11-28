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
