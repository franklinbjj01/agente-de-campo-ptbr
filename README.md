# Field Agent PT-BR — Skills for field technicians and support, without making things up

**Author:** Franklin Melo de Almeida — Belém, Pará, Brazil — IT since 1994 (course at Datacontrol, Belém, mIRC era)
**Development line:** AI agents for field work in Portuguese, on a phone, with no GPU, no datacenter — with human proof before any conclusion.

## What GitHub research showed (Dec 2026)

I researched GitHub Trending from Nov 30 to Dec 10, 2026. What is trending:

- **Agent skills** became the distribution layer: `superpowers` (~332k stars), `Claude-BugHunter` (~34k), `CLI-Anything`, `Firecrawl` (~216k), `cursor/plugins`.
- **Agent memory:** `Hindsight` — 2,236 stars in one day, 69k total — it fixes amnesia between sessions.
- **Local inference:** `Magnitude` — run a large model on an ordinary machine, spreading it across GPU, RAM and SSD.
- **Train your own LLM:** `minimind` — 75k stars.

**What nobody is doing — the gap I found:**

1. Everything is in **English**, for programmers, in the terminal, with a GPU.
2. Nothing is in **Brazilian Portuguese**, for people who work **on the street, on a phone, with no laptop**.
3. No skill covers **technical support and field technicians** — the real work in Brazil: go to the client's home or company, see the problem with your own eyes, fix it, and prove it is fixed.
4. No skill has the rule I use in jiu-jitsu and in IT: **evidence before conclusion. A hypothesis does not become a fact because it was repeated.**

## The line that had not been discussed yet

> **A field agent that does not make things up.**
>
> An AI agent in PT-BR that helps a field technician, but never concludes alone: it asks for a photo, a description, an address, and a test. It only marks "fixed" when there is proof — a photo, a test done, the client confirming.
>
> It works on a phone, offline while taking notes, with no GPU, no subscription. It is the opposite of the English terminal agent: it is a street agent, in Portuguese, with a human in charge.

This joins the 3 things only I join: **IT since 1994 + field technician in Belém (FindUP / NetSupport) + black belt in jiu-jitsu** — where the rule is the same: hold a position for 3 seconds before scoring a point, and prove it before saying it is fixed.

## What is in this repository

- `index.html` — a working demo in the browser: a field-service checklist.
- `skill-suporte-campo.md` — the skill in PT-BR: how the agent must act, what it must never invent, and the checklist.
- `checklist-campo.json` — the checklist in an open format, to use in any app.
- `LINHA-DE-DESENVOLVIMENTO.md` — the full line, in Portuguese, with what to research, what to build, and what to measure.

## Test it in 1 minute

1. Open `index.html` on your phone or computer.
2. Write the client's problem, check what you saw and tested.
3. It only shows "FIXED" when evidence is checked. Without evidence, it stays "PENDING".

## How to help it grow

- Test the checklist on a real job and tell me what is missing — WhatsApp +55 91 98430-7299.
- Are you a field technician in Belém? Join the Técnico na Hora network.
- Are you a developer? Open an issue with a new PT-BR skill for support.

## Contact

- WhatsApp: +55 91 98430-7299
- Instagram: @franklinbjj01
- GitHub: @franklinbjj01
- Academy: https://academiadejiujitsufranklinalmeida.netlify.app
- Técnico na Hora: https://github.com/franklinbjj01/tecnico-na-hora
- KAMON Ω: https://github.com/franklinbjj01/kamon-omega

Franklin Almeida — Belém, Pará, Brazil — 2026
