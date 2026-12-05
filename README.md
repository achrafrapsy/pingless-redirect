# pingless-redirect

Redirect page for `pingless.abrdns.com`, served by GitHub Pages.

Anyone who visits the domain is redirected to the PingLess privacy page:
https://admin.ping-less.workers.dev/privacy

DNS: four A records at the apex of `pingless.abrdns.com` pointing to
GitHub Pages (185.199.108.153, 185.199.109.153, 185.199.110.153,
185.199.111.153). The custom domain is set by the `CNAME` file.
