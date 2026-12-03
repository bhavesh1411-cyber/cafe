<div align="center">

[![MIST & MUG — A Digital Café Journal](readme-assets/journal-opening.svg)](https://mist-and-mug.onrender.com/)

### Coffee tastes different above the clouds.

**[☕ ENTER THE CAFÉ](https://mist-and-mug.onrender.com/)** · **[📊 VIEW DASHBOARD DEMO](https://mist-mug-dashboard.onrender.com/)**

[The Experience](#the-experience) · [Cinematic Arrival](#cinematic-arrival) · [Architecture](#behind-the-atmosphere) · [Quality](#quality--performance) · [Run Locally](#run-locally)

</div>

---

## Welcome to the mountains


![Mist & Mug cover](readme-assets/cover.png)

**Mist & Mug** is a fictional, Mussoorie-inspired digital café built as an educational project. It combines atmospheric hospitality design, interactive customer experiences, a structured recommendation system, and a separate analytics dashboard demonstration.

> **Come in. It's cold outside.**

## Cinematic arrival

The website opens with a **Three.js/WebGL coffee sequence**: ice → espresso pour → transparent glass filling → branded takeaway cup → café homepage. The latest sequence is approximately **5.6 seconds** with a shorter transition after espresso reaches the ice. It includes an intro skip option and a fallback if the animation fails.

**Why this matters:** the intro is part of the brand storytelling, but it also adds time before visitors reach the homepage. Visitors can skip it, and real-world startup performance still needs to be remeasured after deployment.

<details>
<summary><b>How the opening experience works</b></summary>

- The browser loads the existing café website and initializes the Three.js scene.
- Procedural geometry and materials illustrate ice, flowing espresso, a filling glass, and a paper cup.
- An animation-completion signal dismisses the intro; a safety fallback prevents a permanent loading screen.
- The original Mussoorie hero is revealed after the intro.

**Note:** This is a stylized real-time 3D animation, not filmed coffee or a physically exact liquid simulation.

</details>

## The experience


![Café experience artwork](readme-assets/discover.png)

| Experience | What visitors can do |
|---|---|
| **Explore the Menu** | Browse categories, search, and combine product filters. |
| **Find My Cup** | Receive preference-based suggestions using structured menu facts and deterministic rules. |
| **Build Your Own Coffee** | Customize a drink and explore demo cart totals. |
| **Find Your Corner** | Choose a reason for visiting and explore atmospheric concept images of seating areas. |
| **Weather Window** | Switch between CLEAR, MIST, and RAIN. |
| **Café Mood & Radio** | Select a mood and opt into café audio; no autoplay. |
| **Bean Drop** | Play a coffee-themed mini-game. |
| **Cloud Passport** | Discover stamps and rewards through the **Explore** navigation. |
| **Postcards, Winterline & Secret Menu** | Explore seasonal and playful interactive experiences. |
| **Reservations & Checkout** | Try simulated booking and ordering flows. |

![Find My Cup recommendation illustration](readme-assets/cup-flow.svg)

![Café Radio visual](readme-assets/radio-wave.svg)

### Visual storytelling

The latest iteration includes atmospheric imagery for **Window Seat, Fireplace, Bookshelf, Game Table, Balcony, and Quiet Corner**. These are fictional concept visuals, not photos of a real Mist & Mug café.

Food photography remains based on the **existing menu images**. The latest clarity pass uses restrained resizing and sharpening without replacing those photographs. Some originals are low resolution, so further upscaling cannot restore missing detail.

## The visitor journey

![Visitor journey](readme-assets/journey-flow.svg)

![Journey artwork](readme-assets/journey.png)

**Visitor journey**

```mermaid
flowchart TD
    A[Visitor arrives] --> B[Cinematic coffee intro]
    B --> C[Explore Mist and Mug]
    C --> D[Menu and filters]
    C --> E[Find My Cup]
    C --> F[Find Your Corner]
    C --> G[Games and Cloud Passport]
    D --> H[Demo cart]
    E --> H
    F --> I[Seating suggestion]
    G --> J[Rewards and discoveries]
```

## Behind the atmosphere


![Engineering artwork](readme-assets/behind.png)

The current café experience is based on **HTML, CSS, JavaScript, and Three.js/WebGL**. Menu data, interactive UI logic, and browser-local state drive the customer-facing demonstration. The separately hosted dashboard is a different application and is **not automatically connected to live website orders**.

**Website architecture**

```mermaid
flowchart LR
    A[Visitor browser] --> B[Static cafe website]
    B --> C[Three.js intro]
    B --> D[Menu and recommendation rules]
    B --> E[Demo cart and reservations]
    B --> F[Games and Passport]
    E --> G[Browser localStorage]
    H[Separate analytics dashboard] --> I[Sample or imported data]
```

The dashboard is a separate demonstration; it is not automatically connected to live café orders.

### What changed in the latest versions

- Added a branded cinematic opening with faster ice-to-glass timing and a final cup reveal.
- Improved first-load presentation to reduce flashes of the homepage or animation controls.
- Reduced HTML/image overhead in a split-assets build; a separate **single-HTML build** is also available.
- Moved **Cloud Passport** from the top navigation into **Explore**.
- Adjusted admin-demo navigation to open the dashboard in the same tab.
- Added atmospheric imagery to **Find Your Corner**.
- Improved image fitting and performed additional clarity processing on the existing food photographs.

These are implementation notes, **not a claim that every browser/device combination has been fully regression-tested**.

## The analytics dashboard

[![Dashboard illustration](readme-assets/dashboard-insights.svg)](https://mist-mug-dashboard.onrender.com/)

A separate demonstration for business analytics and reporting. Its figures come from sample/imported data, not automatically from the café website. The admin entry in the café prototype is **not secure production authentication**.

## Quality & performance

![Historical Lighthouse score visualization](readme-assets/quality-rings.svg)

| Lighthouse category | Historical recorded result |
|---|---:|
| Performance | **76** (additional runs: 74, 74) |
| Accessibility | **98** |
| Best Practices | **96** |
| SEO | **100** |

*Historical measurements only; these are not fresh Lighthouse scores for the latest deployed build.*

Performance engineering has included image compression, responsive assets, reducing inline HTML payload, and reducing Three.js startup work. **The cinematic intro itself still introduces an intentional wait** before the homepage. Actual first-load and repeat-load times vary by device and connection.

## Run locally

**Option A — Single-file build:** Open the standalone website HTML in a modern browser with an internet connection for its external Three.js dependency.

**Option B — Split-assets build:** Keep `index.html`, `intro.html`, and the complete `assets/` directory together, then serve the directory with a local HTTP server:

```bash
python3 -m http.server 8765
```

Visit `http://localhost:8765/`. On Windows, `py -m http.server 8765` is another option.

> The README showcase graphics in this folder are **documentation assets**, not the entire deployable website. Use the actual website build for deployment.

## Meet the team

Bhavesh Gupta · Aradhy Shukla · Divyanshi Varshney · Rohan Kumar Jha · Shakir Mohammad · Vaidik Mittal

## Transparency

Mist & Mug is a **fictional educational café concept**. Orders, checkout, payments, reservations, reward balances, and order tracking are demonstrations, not live commercial services. Find My Cup uses structured data and rule-based selection; do not describe it as a verified live paid AI API integration. Images of fictional café interiors are concept imagery.

---

<div align="center">


**[STEP INSIDE MIST & MUG](https://mist-and-mug.onrender.com/)**

<sub>Made for slow mornings, long conversations, and weather that changes its mind.</sub>

</div>
