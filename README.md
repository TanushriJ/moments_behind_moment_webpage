# Moments Behind Money

> **Know where your money goes. Understand what it means.**

A privacy-first clarity layer between your bank and your financial decisions.

---

## Page Architecture & Layout

1. **Hero Section**:
   - The original headline and full supporting paragraph, followed by the three-part *Where we fit in* panel: *Your bank statement → Your financial clarity → Your decisions*.
   - The live walkthrough occupies approximately 60% of the desktop hero beside the unchanged copy. The three-part *Where we fit in* panel uses tighter spacing. One compact heading switches between *Upload*, *Understand*, and *Explore*, with previous/next controls and Replay. The preview matches the copy's height, with a 640px minimum; the columns stack below 1000px. Upload shows the file above its extracted transactions, Understand shows the chart above the selected story, and Explore places its sample questions above a scrollable conversation. The conversation retains Lora typography and its reading scroll, which stops when the visitor scrolls or touches the thread.
   - On beta, both primary links say “Join the waitlist” and lead to the signup section (`#join`); the quieter link opens the live walkthrough.
2. **Interactive Demo (`#welcome-walkthrough`, inside the hero)**: All three steps share the available preview frame. The CSV arrives, transaction rows appear and are categorized, then the cumulative chart draws and a preview cursor clicks April to reveal its story. Upload animations run at half speed; the cursor reaches April sooner, followed by a 6.5-second reading pause. The chat types and sends a sample question, shows a thinking indicator, streams the answer, and holds it for 12 seconds. The unusual-expenses answer has no chart; May's breakdown uses vertical bars, with a pie view available. Each loop rotates to the next sample question. Clicking Replay or the Upload title restarts the full walkthrough; other interactions take over. Playback stops offscreen and in background tabs. Reduced motion shows completed states without automatic playback. The active step title supports arrow keys, Home, and End; chart months support Enter and Space. The composer recognizes subscriptions, unusual expenses, and May.
3. **Privacy Shield (`02 / USEFUL PATTERNS: PRIVACY DETAILS`)**: Side-by-side masking and scaling examples, followed by the flow *Your statement* → *Privacy Shield* → *AI Analysis* → *Your Answer*. The file-stays-local explanation appears once in the details beneath the visual.
4. **Waitlist Signup**: Existing signup integration.

The walkthrough uses preset fictional figures; it does not parse uploaded files or call an AI service. May's €16,400 earned, €12,110 spent, and €4,290 kept are running totals through May. May alone has €3,106 income and €2,749 spending, including the €1,850 Greece trip. Recording a month toggles a marker for the current page session. The Privacy Shield illustrates the intended product flow.

---

## Technology Stack

The project is built entirely with lightweight, dependency-free web technologies:

- **HTML5**: Semantic markup, accessible roles, ARIA attributes, and SVG graphics.
- **Vanilla CSS**: The custom *Morning Fog* design system utilizing CSS Custom Properties, responsive clamp typography, and CSS Grid/Flexbox layouts.
- **Vanilla JavaScript**: Lightweight controllers for text scrambling, count-up animations, interactive chat simulation, chart toggle states, and form validation.
- **Zero build steps**: No npm packages, bundlers, or frameworks required. Runs directly in any modern browser.

---

## Local Development & Preview

Serve the repository root directory with any standard static web server:

```bash
# Python 3 built-in HTTP server
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser.

---

## Project Structure

```
├── index.html        # Main landing page markup
├── styles.css        # Morning Fog design system, layout, and component styles
├── script.js         # Interactive walkthrough, chat scenarios, chart toggles, and signup
├── favicon.svg       # Brand favicon
└── README.md         # Project documentation and architectural overview
```

---
Deployment in main for joning the try it now:
https://finance-clarity-tool-watlist.jajootanushri.workers.dev/

Deployment in beta for waitlist:

https://moments-behind-moment-webpage.jajootanushri.workers.dev/


Cloudflare link to dashboard:
https://dash.cloudflare.com/0b97f3548b4c44fa9e561e553c74098e/workers/services/view/moments-behind-moment-webpage/production/builds/dfbda9ba-d7ed-4e94-a620-c2439d6ac036

## Deployment

Deploy `index.html`, `styles.css`, `script.js`, and `favicon.svg` to any static web host (such as Cloudflare Pages, GitHub Pages, Vercel, or Netlify). No server runtime or build script is required.
