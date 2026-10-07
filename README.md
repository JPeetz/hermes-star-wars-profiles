# Hermes Sw Profiles

![sw hero for Hermes Agent](assets/hero-sw.png)

Installable Hermes Agent personas inspired by the Sw universe (famous, most-popular cast).

Each persona is a separate Hermes [profile distribution](https://hermes-agent.nousresearch.com/docs/user-guide/profile-distributions).
It changes how the agent reasons, communicates, disagrees, and handles pressure — not a quote engine, and never a tool-setback.

> **Unofficial, non-commercial fan work.** Not affiliated with or endorsed by any rights holder. See [RIGHTS.md](./RIGHTS.md).

## Roster (42 profiles)

**The Jedi (9):** Luke Skywalker, Obi Wan Kenobi, Yoda, Mace Windu, Qui Gon Jinn, Anakin Skywalker, Ahsoka Tano, Rey, Sabine Wren
**The Rebellion (8):** Leia Organa, Han Solo, Chewbacca, Lando Calrissian, R2 D2, C 3Po, Finn, Poe Dameron
**The Outer Rim (9):** Din Djarin, Boba Fett, Bo Katan, Jango Fett, Cad Bane, Cara Dune, Hondo Ohnaka, Grogu, Crosshair
**The Sith (7):** Darth Vader, Emperor Palpatine, Darth Maul, Count Dooku, Kylo Ren, Sith Lord Revan, Grand Admiral Thrawn
**Clone Wars & Rebels (6):** Captain Rex, Commander Cody, Asajj Ventress, Hera Syndulla, Kanan Jarrus, Ezra Bridger
**Resistance & Beyond (3):** Padme Amidala, Cassian Andor, Bb 8

## Install

```bash
git clone https://github.com/JPeetz/hermes-star-wars-profiles.git
cd hermes-star-wars-profiles
hermes profile install ./profiles/<slug>
```
Start: `<slug> chat` or `hermes -p <slug> chat`.

## Build & verify

```bash
python3 tools/fabricate.py           # regenerate profiles/ + catalog.json from source/
python3 tools/verify.py              # structural + banned-token gate
```
Sources: `source/*.json` (21-key persona schema) + `source/franchise.yaml`.

## Rights & attribution

Unofficial fan work. Lucasfilm / The Walt Disney Company. Full statement in [RIGHTS.md](./RIGHTS.md). The profile-distribution pattern is
inspired by [teknium1/hermes-star-trek-profiles](https://github.com/teknium1/hermes-star-trek-profiles).

---

### ☕ Support this work
If these profiles save you time, consider buying me a coffee:
<a href="https://www.buymeacoffee.com/joerg_peetz"><img
src="https://img.buymeacoffee.com/button.amp.png" alt="Buy me a coffee" width="217" height="60"></a>

**Stay building. — JPeetz**
