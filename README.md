<div align="center">

<a href="https://mist-and-mug.onrender.com/"><img src="title-typewriter.gif" alt="MIST & MUG animated text title" width="100%"></a>

<img src="changing-taglines.gif" alt="Changing animated café taglines" width="100%">

[![Enter the cafe](https://img.shields.io/badge/ENTER_THE_CAF%C3%89-LIVE_EXPERIENCE-193F31?style=for-the-badge)](https://mist-and-mug.onrender.com/)
[![Dashboard](https://img.shields.io/badge/EXPLORE-THE_DASHBOARD-B58C57?style=for-the-badge)](https://mist-mug-dashboard.onrender.com/)

**MUSSOORIE · 2,005 M · AN INTERACTIVE CONCEPT CAFÉ**

</div>

---

## A café above the clouds

![Original Mist and Mug cover artwork](cover.png)

**Mist & Mug** is a fictional, Mussoorie-inspired café experience built for a UPES School of Computer Science project. A cinematic mountain atmosphere meets European coffeehouse-inspired editorial design and playful customer interactions.

<div align="center"><img src="journey-typography.gif" alt="Animated text introducing the four steps of the visitor journey" width="100%"></div>

## Explore the experience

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

## The visitor journey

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

## Quality, testing & lessons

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

### *Stay until the fog lifts.*

[**STEP INSIDE MIST & MUG**](https://mist-and-mug.onrender.com/)

<sub>Animated words. Still photographs. A little mountain magic.</sub>

</div>
