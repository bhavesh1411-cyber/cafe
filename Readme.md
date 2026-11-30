<div align="center">

<a href="https://mist-and-mug.onrender.com/">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:102A22,50:24523D,100:B98A56&height=230&section=header&text=MIST%20%26%20MUG&fontColor=F8EBD8&fontSize=64&fontAlignY=37&desc=COME%20IN.%20IT%27S%20COLD%20OUTSIDE.&descAlignY=61&descSize=18&animation=fadeIn" alt="Mist and Mug — Mussoorie-inspired café experience" width="100%" />
</a>

<a href="https://mist-and-mug.onrender.com/">
  <img src="https://readme-typing-svg.demolab.com?font=Georgia&weight=600&size=23&duration=3000&pause=900&color=C69B65&center=true&vCenter=true&width=700&lines=An+interactive+caf%C3%A9+above+the+clouds;Mussoorie+%C3%97+European+coffeehouse;Not+just+a+website.+A+little+escape.;Made+for+slow+mornings+and+curious+minds" alt="Animated introduction to Mist and Mug" />
</a>

**A fictional Mussoorie-inspired café, reimagined as an interactive digital experience.**

[![Visit the café](https://img.shields.io/badge/ENTER_THE_CAF%C3%89-LIVE_WEBSITE-1B4234?style=for-the-badge&logo=googlechrome&logoColor=white)](https://mist-and-mug.onrender.com/)
[![Project](https://img.shields.io/badge/UPES-CS--1_PROJECT-B98A56?style=for-the-badge)](#about-the-project)
[![Status](https://img.shields.io/badge/STATUS-EDUCATIONAL_DEMO-526E5B?style=for-the-badge)](#important-demo-disclosures)

<sub>✦ MUSSOORIE · 2,005 M ABOVE THE ORDINARY ✦</sub>

</div>

---

## ☕ About the project

**Mist & Mug** is an interactive, fictional café experience inspired by the misty hills of Mussoorie, the charm of European coffeehouses, and modern editorial web design. Instead of simply listing products, the website invites visitors to explore a mood, discover drinks, personalize a cup, play, and linger.

> *“Come in. It's cold outside.”*

**Built for:** UPES School of Computer Science · CS-1 Project-Based Learning  
**Website:** https://mist-and-mug.onrender.com/  
**Concept:** Fictional educational prototype — not a real operating café.

## ✨ Explore the experience

<table>
<tr><td width="50%"><strong>🌫️ Atmospheric arrival</strong><br/>Mountain-inspired hero, editorial typography, and an immersive entrance.</td><td width="50%"><strong>📖 Discover the menu</strong><br/>Browse categories, search, and filter by dietary and drink preferences.</td></tr>
<tr><td><strong>☕ Find My Cup</strong><br/>Preference-driven drink recommendations grounded in structured menu rules.</td><td><strong>🧪 Build Your Own Coffee</strong><br/>Customize a drink, see the calculated price, and add it to the demo cart.</td></tr>
<tr><td><strong>🪟 Weather Window</strong><br/>Switch between clear, mist, and rain atmospheres.</td><td><strong>🎵 Café Mood & Radio</strong><br/>Opt-in music and ambience controls for a cozy browsing experience.</td></tr>
<tr><td><strong>🎮 Bean Drop</strong><br/>A playful mini-game with a local score and rewards experience.</td><td><strong>🎟️ Cloud Passport</strong><br/>Collect stamps, earn Cloud Coins, and explore demo rewards.</td></tr>
<tr><td><strong>💌 Postcards & Winterline</strong><br/>Create scenic postcards and discover sunset-inspired interactions.</td><td><strong>🪑 Reservations & ordering</strong><br/>Guided simulated booking and order journeys; no real payment or table inventory.</td></tr>
</table>

## 🎬 The visitor journey

<div align="center">

```mermaid
flowchart LR
    A[Arrive in the mist] --> B[Explore the menu]
    B --> C{Choose your path}
    C --> D[Find My Cup]
    C --> E[Build your coffee]
    D --> F[Demo cart]
    E --> F
    F --> G[Simulated order journey]
    B --> H[Games and rewards]
    B --> I[Discover your corner]
```

</div>

## 🖼️ Visual gallery

<!-- Replace the placeholders below with actual screenshots saved in your repository. -->
<!-- Suggested files: assets/screenshots/hero.png, menu.png, coffee-builder.png, weather.png -->

> **Gallery ready:** Add screenshots of the *actual deployed site* to `assets/screenshots/`, then uncomment the gallery block below. This avoids broken image links and prevents unrelated stock images from being presented as project screenshots.

<!--
<table>
<tr><td><img src="assets/screenshots/hero.png" alt="Mist and Mug homepage" width="100%" /></td><td><img src="assets/screenshots/menu.png" alt="Editorial café menu" width="100%" /></td></tr>
<tr><td><img src="assets/screenshots/coffee-builder.png" alt="Coffee customization" width="100%" /></td><td><img src="assets/screenshots/weather.png" alt="Weather Window" width="100%" /></td></tr>
</table>
-->

## 🛠️ Technology & architecture

The customer-facing project has been developed as a lightweight HTML/CSS/JavaScript experience, deployed through GitHub and Render. Some experiences use browser-local storage. A separate dashboard has been developed as part of the wider team project; **the website and dashboard should not be assumed to share live operational data**.

```mermaid
flowchart TD
    V[Visitor] --> UI[HTML · CSS · JavaScript website]
    UI --> MENU[Structured menu data]
    UI --> RULES[Rule-based recommendations]
    UI --> LOCAL[Browser-local demo state]
    UI --> DEMO[Simulated checkout and reservations]
    OWNER[Café dashboard prototype] --> DATA[Sample or imported reporting data]
```

**Key engineering priorities:** preservation of existing interactions, responsive image presentation, accessibility, reliable demo behavior, and careful distinction between AI-generated claims and verified behavior.

## 📊 Lighthouse — desktop testing

<div align="center">

| Performance | Accessibility | Best Practices | SEO |
|:--:|:--:|:--:|:--:|
| **76** | **98** | **96** | **100** |

<img src="https://img.shields.io/badge/PERFORMANCE-76%2F100-E9A23B?style=flat-square" alt="Lighthouse performance 76 out of 100" />
<img src="https://img.shields.io/badge/ACCESSIBILITY-98%2F100-0BBD74?style=flat-square" alt="Accessibility 98 out of 100" />
<img src="https://img.shields.io/badge/BEST_PRACTICES-96%2F100-0BBD74?style=flat-square" alt="Best Practices 96 out of 100" />
<img src="https://img.shields.io/badge/SEO-100%2F100-0BBD74?style=flat-square" alt="SEO 100 out of 100" />

</div>

> Desktop Lighthouse measurements included **76, 74, and 74** for performance across separate runs. The 76 score is shown above as a documented example, **not** a guarantee of current performance. Re-run Lighthouse on the latest deployment for updated measurements.

## 🔍 Engineering and quality journey

| Challenge | What we learned |
|---|---|
| AI-assisted implementation can diverge from specifications | Compare generated code and user-facing behavior with the original requirements. |
| Remote image assets may fail after deployment | Verify real asset paths and preserve working fallbacks. |
| Browser-only API calls are not a secure production AI backend | Use deterministic fallback honestly; never embed secret API keys in client code. |
| Demo reservations are not shared availability | Label local reservations as simulated until a real backend exists. |
| Performance scores can vary | Compare multiple measurements and avoid claiming unsupported improvements. |

## 🧭 How to explore

1. Open the [live website](https://mist-and-mug.onrender.com/).
2. Explore the menu and its filters.
3. Try a personalized drink experience and customize a coffee.
4. Visit the Weather Window, Café Radio, and interactive experiences.
5. Try the demo cart, reservation flow, Passport, and Bean Drop.

## ⚠️ Important demo disclosures

- **Fictional café:** Mist & Mug is an educational concept, not an operating business.
- **Payments and orders:** Checkout and order tracking are simulated; no real payment is processed.
- **Reservations:** Booking is a demonstration and does not reserve a physical table or synchronize availability across visitors.
- **Find My Cup:** The dependable recommendation path is deterministic/rule-based. Earlier browser-direct AI API experiments were not verified as a working production integration.
- **Dashboard:** Reporting data should not be represented as real café transactions unless it is explicitly imported and verified.
- **Photography:** Scenic visuals are concept imagery and should not be described as photographs of a real Mist & Mug café.

## 👥 Project team

| Member | Area |
|---|---|
| Bhavesh Gupta | Website development, integration, testing and deployment |
| Aradhy Shukla | Dashboard development and analytics |
| Shakir Mohammad | Initial and final website prompting / creative direction |
| Divyanshi Varshney | UX and accessibility evaluation *(verify completed scope)* |
| Rohan Kumar Jha | Functional QA *(verify completed scope)* |
| Vaidik Mittal | Team contribution *(confirm role before publication)* |

> Update the contribution descriptions to match each member's verified work before publishing.

## 🔗 Project links

- **Live café:** https://mist-and-mug.onrender.com/
- **Source code:** You are viewing this repository.
- **Dashboard:** Add the verified current dashboard URL here if you want it publicly linked.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:102A22,50:24523D,100:B98A56&height=115&section=footer" alt="Mist and Mug decorative footer" width="100%" />

### *Stay until the fog lifts.* ☕

<sub>Designed with curiosity. Refined through testing. Built for the experience.</sub>

</div>
