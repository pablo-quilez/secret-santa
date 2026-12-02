# 🎁 Secret Santa · Amigo invisible

Secret Santa draw in your browser. **No email, no signup, no database.**

## How it works
1. The organizer types the names and the exclusions: one group per line (`Ana, Luis, Marta`), nobody gives to someone in their own group, either way. A live diagram shows who can draw whom, and every line is checked (unknown names, impossible draws…).
2. The page draws in the browser and gives one link per person, with two buttons each: copy a ready-made message or just the link. The organizer never sees the result.
3. Each person opens their link: *"This link is for Ana — I'm Ana, show me"* → who they give a gift to.

## Privacy by design
- Each link carries only its own result, after the `#`. Browsers never send that part to the server, so the host never sees it.
- The result is scrambled so it can't be read at a glance in the URL or in a chat preview. This is **not** encryption: it is there to avoid temptation, not to stop someone determined.
- The page's Content-Security-Policy forbids any request: no fonts, no analytics, no cookies.
- In case the page closes before every link is sent, the draw is kept in the organizer's own browser (localStorage) for 60 days or until *Finish and delete*. A *panel link* (also after `#`) reopens the list on another device; it contains the whole draw, so it's only for the organizer.
- One file, `index.html`, no dependencies, no build. Read it.

## Run it
Open `index.html` through any static server (e.g. GitHub Pages). Links point to wherever the page is hosted.

---

## Amigo invisible (español)
Sorteo de amigo invisible en el navegador, **sin correos, sin registro y sin base de datos**. El organizador escribe los nombres y las exclusiones, la página sortea y le da un enlace por persona (no ve el resultado). Cada uno abre el suyo, confirma que es él y ve a quién le toca. El resultado viaja dentro del enlace, tras el `#`, que nunca llega al servidor.
