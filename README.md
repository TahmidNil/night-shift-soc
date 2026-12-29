# Night Shift SOC

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

An AI called WARDEN runs a security operations center. You are its junior human analyst.

**Play:** https://tahmidnil.github.io/night-shift-soc/

WARDEN hands you five security alerts. Read the evidence, ask one question if you need to, then stamp each ticket:

- **Close** if it's harmless
- **Contain** if cutting off one account or device fixes it
- **Escalate** if it's too big for you

You have to explain every stamp. WARDEN marks your reasoning, writes your performance review and may, eventually, promote you.

## How it works

- It's a static page: `index.html`, `style.css` and `app.js`. There is no build step and no server.
- Players sign in with the Pollinations connect button and pay from their own balance. Quest credit works.
- It uses `openai/gpt-5.4-nano` for the shift briefing, WARDEN's answers, the marking and the review. The sign-in asks for that model only.
- The 16 alerts and their correct decisions are written in `app.js`. The decision is worth 60 points and is checked in code. The AI marks only the reasoning, worth 40, so it can't call a wrong decision right.
- Shift count and best score stay in the browser's local storage.

Every company, person and alert in the game is made up.

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

Built with help from Claude.

## License

MIT
