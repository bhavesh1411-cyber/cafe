<div align="center">

<a href="https://mist-and-mug.onrender.com/"><img src="arrival.gif" alt="Animated Mist and Mug branded introduction" width="100%" /></a>

# MIST & MUG
### *Come in. It's cold outside.*

<img src="https://readme-typing-svg.demolab.com?font=Georgia&size=22&duration=2500&pause=650&color=BB9361&center=true&vCenter=true&width=760&lines=Above+the+clouds%2C+there%27s+coffee.;Not+another+caf%C3%A9+website.;Pick+a+cup.+Find+a+corner.;Stay+until+the+fog+lifts." alt="Typing animation cycling through Mist and Mug messages" />

[![Open café](https://img.shields.io/badge/ENTER_THE_CAF%C3%89-OPEN_LIVE_DEMO-193F31?style=for-the-badge)](https://mist-and-mug.onrender.com/)
[![Dashboard](https://img.shields.io/badge/EXPLORE-DASHBOARD-B58C57?style=for-the-badge)](https://mist-mug-dashboard.onrender.com/)
[![Project](https://img.shields.io/badge/UPES-CS--1_PROJECT-56715E?style=for-the-badge)](#the-story)

**MUSSOORIE · 2,005 M · AN INTERACTIVE CONCEPT CAFÉ**

</div>

---

## The story

**Mist & Mug** is a fictional, Mussoorie-inspired café experience built as a UPES School of Computer Science project. It combines mountain atmosphere, European coffeehouse-inspired editorial design, and playful interactions. This is an **educational prototype**, not a real operating café.

<div align="center"><img src="explore.gif" alt="Animated editorial exploration artwork" width="100%" /></div>

## Open a door, not a feature list

<table>
<tr><td width="50%"><b>☕ Explore the menu</b><p>Browse café categories, search drinks, and combine preference filters.</p></td><td width="50%"><b>✦ Find My Cup</b><p>Explore preference-based drink suggestions with deterministic menu constraints and fallback logic.</p></td></tr>
<tr><td><b>🧪 Build Your Own Coffee</b><p>Choose ingredients, view price updates, and add a personalized cup to the demo cart.</p></td><td><b>🪟 Weather Window</b><p>Change the mountain view between clear, mist, and rain.</p></td></tr>
<tr><td><b>🎵 Café Mood & Radio</b><p>Opt-in music, ambience, and atmosphere controls.</p></td><td><b>🎮 Bean Drop & Cloud Passport</b><p>Play, collect local stamps, and explore fictional rewards.</p></td></tr>
<tr><td><b>💌 Postcards & Winterline</b><p>Create a scenic postcard and discover sunset-inspired experiences.</p></td><td><b>🪑 Visit & Order</b><p>Explore a simulated reservation, cart, and order journey.</p></td></tr>
</table>

## A journey through the café

<div align="center"><img src="journey-motion.gif" alt="Animated visitor journey illustration" width="100%" /></div>

```mermaid
flowchart LR
    A[Arrive in the mist] --> B[Explore the menu]
    B --> C{Choose a path}
    C --> D[Find My Cup]
    C --> E[Build a custom coffee]
    D --> F[Demo cart]
    E --> F
    F --> G[Simulated order journey]
    B --> H[Games and rewards]
    B --> I[Find your corner]
```

<details>
<summary><b>☕ Click to explore the interactive experiences</b></summary>

- **Find My Cup:** preferences, budget and dietary constraints.
- **Smart Cart:** item quantities and customizable drinks.
- **Café Mood:** selectable visual moods and optional sound.
- **Cloud Passport:** browser-local stamps and rewards.
- **Bean Drop:** a small interactive game.
- **Misty reservations:** an educational, simulated booking experience.

</details>

## Behind the atmosphere

![The technology behind Mist and Mug](behind.png)

```mermaid
flowchart TB
    V[Visitor] --> W[Static café website]
    W --> M[Menu and preferences]
    W --> C[Demo cart and reservation flow]
    W --> X[Games and atmosphere]
    C --> L[(Browser-local storage)]
    X --> L
    O[Owner / reviewer] --> D[Separate dashboard demo]
    D --> S[Sample or imported sales data]
```

## Engineering notes

| Topic | What we learned |
|---|---|
| AI-generated interfaces | Generated code needs human inspection and real browser testing. |
| Visual assets | Image paths, crop behavior, and deployment packaging must be checked together. |
| Recommendation integrity | Structured menu constraints should not be overridden by generated explanations. |
| Accessibility | Keyboard access, labels, and reduced-motion behavior matter alongside visual polish. |
| Performance | Repeated desktop Lighthouse scores were **76 / 74 / 74**, with Accessibility **98**, Best Practices **96**, and SEO **100** in the documented runs. |

<details>
<summary><b>📈 Expand the Lighthouse results</b></summary>

| Audit | Recorded score |
|---|---:|
| Performance | 76 (one run); 74 and 74 (other runs) |
| Accessibility | 98 |
| Best Practices | 96 |
| SEO | 100 |

Scores are historical measurements and can change by device, network, and deployment.

</details>

## The people behind the project

**Bhavesh Gupta · Aradhy Shukla · Divyanshi Varshney · Rohan Kumar Jha · Shakir Mohammad · Vaidik Mittal**

## Important demo disclosures

> Mist & Mug is a fictional educational prototype. Orders, payments, reservations, rewards, and order progress are **not connected to a real café**. The dashboard is a separate demonstration; its data should not be presented as live café sales. The admin entry is not production-grade authentication. Find My Cup can use deterministic fallback rules and should not be described as a verified live AI service.

---

<div align="center">

![The visitor journey, illustrated](journey.png)

### *Stay until the fog lifts.*

[**STEP INSIDE MIST & MUG**](https://mist-and-mug.onrender.com/)

<sub>Designed to be explored, not just scrolled.</sub>

</div>
