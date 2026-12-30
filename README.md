# Mateusz Piernikarczyk (`@Piernikon`)

**Digital Products, Process Automation & AI Agent Workflows · Product Ops · Maker**  
Gdańsk, Poland · [mateuszpiernikarczyk.pl](https://mateuszpiernikarczyk.pl/) · [LinkedIn](https://www.linkedin.com/in/mateuszpiernikarczyk/) · [Claude Videos (YouTube)](https://www.youtube.com/watch?v=Z6Ka7sVVfgc&list=PL69H_u2EM-Uu-LPHgvz4Re2is8cLiKHZ4&index=2)

---

### O mnie / About Me

Projektuję i wdrażam produkty cyfrowe, automatyzacje procesów oraz systemy oparte na agentach AI. Najpierw rozpisuję proces, potem dobieram narzędzie - agent przygotowuje wynik, człowiek go zatwierdza (*Human-in-the-Loop*), z podziałem na trzy strefy danych pod RODO i automatycznymi testami przed publikacją.

I design and ship digital products, process automation, and AI agent workflows. Process first, tool second - the agent prepares the output and a human approves it (*Human-in-the-Loop*), backed by three GDPR-oriented data zones and automated pre-release checks.

---

### Wybrane projekty publiczne / Featured Public Repositories

| Repozytorium / Repository | Zakres i architektura / Scope & Architecture | Stack |
|---|---|---|
| **[`llm-wiki-toolkit`](https://github.com/Piernikon/llm-wiki-toolkit)** | **Deterministic Guardrails & Hybrid FTS5 Search for Agentic Knowledge Bases.** Zestaw narzędzi zaprojektowanych i wdrożonych z agentami AI do utrzymania bazy wiedzy *LLM Wiki* (koncepcja [Andrej Karpathy - LLM Wiki](https://x.com/karpathy)): wyszukiwarka **SQLite FTS5**, strażnik pre-commit weryfikujący **pochodzenie głosu (`głos:`)**, chronologię decyzji i linki, auto-kompilator indeksów oraz kolejka **Anthropic Message Batches API**. | `Architecture & Specs` · `SQLite FTS5` · `Anthropic Batch API` · `Git Hooks` · `Obsidian` |
| **[`epaper-storm-station`](https://github.com/Piernikon/epaper-storm-station)** | **7.5" e-Paper Outdoor Storm Warning & Indoor Weather Station (ESP32 + Parametric CAD).** Projekt produktowy, logika alarmów pogodowych i parametryczna obudowa 3D rozwijane z agentami AI: alarm wichurowy, 3-godzinny trend baryczny, analiza punktu rosy, testy oraz obudowa do druku 3D. | `Product Design` · `ESP32` · `Open-Meteo` · `3D CAD (build123d)` · `SVG` |

### Wybrane realizacje WWW / Selected Web Projects

- **[mateuszpiernikarczyk.pl](https://mateuszpiernikarczyk.pl/)** - wizytówka i portfolio zbudowane z agentami AI (Astro, Cloudflare Pages, Turnstile, testy formularza i nagłówków bezpieczeństwa).
- **[modelarnia-gdanska.pl](https://modelarnia-gdanska.pl/)** - strona statyczna na Cloudflare Workers (133 przekierowania 301, podgląd 3D ładowany na żądanie, 54 zdjęcia bez EXIF, 84 testy automatyczne).
- **[paulinapiernikarczyk.pl](https://paulinapiernikarczyk.pl/)** - szybka strona statyczna na Cloudflare Workers (lokalne fonty, Consent Mode v2).

---

### Obszary specjalizacji / Core Domains

- **AI Agent Orchestration & Governance:** Orkiestracja wieloagentowa (Claude Code, OpenAI Codex, Gemini, OpenRouter, Antigravity, Hermes Agent, MCP), bazy wiedzy Markdown (Obsidian), paczki skilli (`SKILL.md`), deterministyczne bramki jakości (pre-commit / GitHub Actions), *Human-in-the-Loop*, trzy strefy danych (RODO) i *single-writer pattern*.
- **Digital Product, Automation & Web Ops:** Ekosystem webowy i LMS (Astro, Cloudflare, WordPress/WooCommerce, Kajabi), automatyzacja przepływów CRM/sprzedaży/obsługi (Zapier, Google Apps Script, REST API, webhooki, Pipedrive, GetResponse), analityka (GA4, Search Console, Clarity, GTM), wewnętrzne narzędzia raportowe.
- **Hardware & Maker Workshop:** Projekty użytkowe na ESP32 (e-paper, czujniki środowiskowe), modelowanie parametryczne 3D CAD wspierane AI oraz druk 3D (PETG / TPU).

---

### Materiały wideo / Video Guides (PL)

- [**Claude Desktop #1 - Kompletny przewodnik po ekosystemie Claude (YouTube infoShare Academy)**](https://www.youtube.com/watch?v=Z6Ka7sVVfgc&list=PL69H_u2EM-Uu-LPHgvz4Re2is8cLiKHZ4&index=2)

---

### Kontakt / Contact

- Portfolio i formularz: [mateuszpiernikarczyk.pl](https://mateuszpiernikarczyk.pl/#kontakt)
- LinkedIn: [linkedin.com/in/mateuszpiernikarczyk](https://www.linkedin.com/in/mateuszpiernikarczyk/)
- Języki / Languages: Polski (ojczysty), English (B2)

---

### Podziękowania i inspiracje / Credits & Upstream Inspirations

Rozwiązania open-source opieram na projektach społeczności:
- **[Andrej Karpathy](https://github.com/karpathy)** - za koncepcję *LLM Wiki*.
- **[Luke Marzen (`lmarzen/esp32-weather-epd`)](https://github.com/lmarzen/esp32-weather-epd)** oraz **[`lumixen/esp32-weather-epd`](https://github.com/lumixen/esp32-weather-epd)** - za fundament oprogramowania dla wyświetlaczy e-paper 7.5" i integrację z Open-Meteo (licencja GPLv3).
- **[`build123d/build123d`](https://github.com/build123d/build123d)** oraz autorzy projektów obudów na Printables (**FrAllard**, **boriss3D**) - za fundamenty parametrycznego CAD i inspiracje konstrukcyjne dla stacji pogodowej.
- **[Anthropic (`anthropics`)](https://github.com/anthropics)** & **[Nous Research (`NousResearch/hermes-agent`)](https://github.com/NousResearch/hermes-agent)** - za wzorce bezpieczeństwa agentów i strukturę skilli (`SKILL.md`).
