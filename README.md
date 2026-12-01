<div align="center">

[![Mist & Mug — The Digital Café Journal](journal-opening.svg)](https://mist-and-mug.onrender.com/)

**[ENTER THE CAFÉ](https://mist-and-mug.onrender.com/) · [EXPLORE THE DASHBOARD](https://mist-mug-dashboard.onrender.com/)**

[Experience](#explore-the-experience) · [Journey](#the-visitor-journey) · [Engineering](#behind-the-atmosphere) · [Quality](#quality-testing--lessons)

</div>

---

## A café above the clouds

![Welcome to the journal](welcome.svg)

![Original Mist and Mug cover artwork](cover.png)

**Mist & Mug** is a fictional, Mussoorie-inspired café experience built for a UPES School of Computer Science project. A cinematic mountain atmosphere meets European coffeehouse-inspired editorial design and playful customer interactions.



## Explore the experience

![Discover the cafe](discover-title.svg)

![Original Mist and Mug discovery artwork](discover.png)

| Experience | What it does |
|---|---|
| **The Menu** | Browse categories, search products, and combine filters. |
| **Find My Cup** | Preference-driven suggestions with structured budget and dietary constraints and rule-based fallback. |
| **Build Your Own Coffee** | Customize ingredients and see demo cart prices update. |
| **Weather Window** | Switch between CLEAR, MIST, and RAIN. |
| **Café Mood & Radio** | Choose an atmosphere and opt into music. |
| **Cloud Passport & Bean Drop** | Explore stamps, fictional rewards, and a mini-game. |
| **Postcards & Winterline** | Create a scenic keepsake and explore sunset-themed visuals. |
| **Misty Reservations** | Try a simulated booking flow. |

![Find My Cup decision flow](cup-flow.svg)

![Cafe Radio waveform illustration](radio-wave.svg)

## The visitor journey

![Animated visitor journey](journey-flow.svg)

![Original Mist and Mug journey artwork](journey.png)

```mermaid
flowchart LR
  A[Arrive] --> B[Explore the menu]
  B --> C{Choose your path}
  C --> D[Find My Cup]
  C --> E[Build Your Own Coffee]
  D --> F[Demo cart]
  E --> F
  B --> G[Games and rewards]
  B --> H[Find your corner]
```

## Behind the atmosphere

![Architecture flow](architecture-flow.svg)

![Original Mist and Mug behind-the-scenes artwork](behind.png)

```mermaid
flowchart TB
  A[Visitor] --> B[Static website]
  B --> C[Menu and recommendations]
  B --> D[Demo ordering and reservations]
  B --> E[Atmosphere and games]
  D --> F[(Browser-local storage)]
  E --> F
  G[Reviewer] --> H[Separate dashboard demo]
  H --> I[Sample or imported sales data]
```

## The owner dashboard

[![Dashboard overview, illustrative chart](dashboard-insights.svg)](https://mist-mug-dashboard.onrender.com/)

The separate dashboard demonstrates sales reporting with sample or imported records; it is not connected to live website orders.

## Quality, testing & lessons

![Historical Lighthouse results](quality-rings.svg)

| Lighthouse audit | Recorded desktop result |
|---|---:|
| Performance | **76** (other runs: 74, 74) |
| Accessibility | **98** |
| Best Practices | **96** |
| SEO | **100** |

*Historical Lighthouse measurements, not guarantees of current scores. Device, network, and deployment conditions affect results.*

<details><summary><b>Open the engineering notes</b></summary>

- AI-generated implementations require independent browser verification.
- Image paths and assets must be deployed together; missing images were a real regression risk.
- Recommendation constraints must come from structured menu data, not invented AI facts.
- Desktop and mobile performance should be measured separately.
- Accessibility and reduced-motion behavior matter alongside animation.

</details>

## Meet the team

Bhavesh Gupta · Aradhy Shukla · Divyanshi Varshney · Rohan Kumar Jha · Shakir Mohammad · Vaidik Mittal

## Demo disclosures

> This is a fictional educational café, not a real business. Ordering, payments, reservations, rewards, and order progress are demonstrations. The dashboard is separate and should not be presented as showing live café transactions. The admin entry is not production-grade authentication. Find My Cup should not be represented as a verified live AI service.

---

<div align="center">

![Stay until the fog lifts](closing.svg)

[**STEP INSIDE MIST & MUG**](https://mist-and-mug.onrender.com/)

<sub>Custom SVG motion. Original static artwork. A little mountain magic.</sub>

</div>
