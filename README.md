# TX Converter — webpage

Landing page for [TX Converter](https://github.com/Xaia/TX-Converter), the multi-threaded
VFX texture converter for Arnold (`.tx`), RenderMan (`.tex` / `.b2r`), and Houdini Karma (`.rat`).

Plain static HTML/CSS — no build step, no framework. Screenshots in
`assets/screenshots/` are real captures of the v2.0.0 Windows desktop UI.

## Local preview

Any static file server works:

```bash
python -m http.server 8080
# http://localhost:8080
```

## Deployment (cloudcake)

Served by the `webpages` docker stack on cloudcake, following the same pattern as
`webpage-wright` / `webpage-pipex`:

1. `~/stacks/webpages/txconverter/` holds `Dockerfile`, `nginx.conf`, and `src/`
   (a clone of this repo).
2. Build: `cd ~/stacks/webpages/txconverter && git -C src pull && docker build -t webpage-txconverter:latest .`
3. The compose service `webpage-txconverter` maps `127.0.0.1:9025 -> 80`.
4. Cloudflare tunnel: `txconverter.xaia.ovh -> http://127.0.0.1:9025`
   (entry in `/etc/cloudflared/config.yml`, then restart `cloudflared`).

The page is dark-themed and uses the app's exact palette (see `assets/css/style.css`
tokens at the top of the file). Fonts are Roboto / Roboto Mono via Google Fonts with
system fallbacks.