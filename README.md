# Task 2 — AI Content Marketing Using No-Human Talking-Product UGC Ads

An agency-grade, reusable AI prompt engineering system for generating **scroll-stopping, No-Human AI Talking-Product UGC ads**—where the real product itself (a sweet inside a glass counter, a handwoven silk saree, a custom-ground coffee bag, a facial serum bottle, or a spiral-bound report) speaks directly to viewers across **Instagram Reels**, **Paid Meta/Instagram Ads**, and **YouTube Shorts**.

---

## 1. Why No-Human Talking-Product Ads?
Traditional talking-head ads often blend into the feed. **AI Talking-Product UGC ads** put 100% of visual attention on the actual product—combining an unexpected 0–3s object hook, macro texture shots, authentic conversational speech, and zero dependency on human models.

`Verified Brand Brief -> Talking-Product Persona -> 5-Hook Generator -> Timed Framework Script (Problem -> Solution -> CTA) -> Platform & AI Video Prompts`

---

## 2. Local Businesses Covered (5 Categories, 25 Hooks)
1. **Primary Real Local Business:** **Blue Tokai Coffee Roasters — Indiranagar** (*Cafe & Retail Coffee*, Defence Colony, Bengaluru — Talking Single-Origin Coffee Pack & Sourdough Plate; verified hours `8:00 AM – 11:00 PM`, phone `+91 9810157426`, zero invented prices/offers).
2. **Kesar Heritage Mithai & Bakes** (*Sweet Shop & Bakery*, Jayanagar — Talking Golden Motichoor Ladoo & Kaju Katli inside the transparent glass counter).
3. **Kaveri Silk & Saree Emporium** (*Saree & Ethnic Wear Boutique*, Jayanagar — Talking Handwoven Kanjeevaram Silk Saree & Zari Border).
4. **Aura Glow Beauty Salon & Studio** (*Beauty Salon & Spa*, Koramangala — Talking Hydrating Facial Serum Bottle & Sanitized Styling Brush).
5. **SwiftPrint Xerox & Document Hub** (*Xerox & Printing Centre*, Malleshwaram — Talking Spiral-Bound Project Report & Laser Printer).

---

## 3. Prompt Logic & Ad Frameworks
All reusable prompts live in [prompts/ugc-prompt-templates.json](prompts/ugc-prompt-templates.json) and [prompts/UGC_PROMPT_SYSTEM.md](prompts/UGC_PROMPT_SYSTEM.md):

- **Master No-Human UGC Prompt (`masterUgcPrompt`):** Enforces zero humans on camera, assigns `{{talking_product_persona}}`, applies strict non-fabrication guardrails, and outputs 5 hooks + timed script + CTAs + caption.
- **5-Angle Talking-Product Hook Generator (`multiHookPrompt`):** *Relatable Problem*, *Curiosity/Pattern-Interrupt*, *Object-Confession/POV*, *Contrarian*, and *Routine/Result*.
- **Script Builder (`frameworkScriptPrompt`):** Outputs `0:00–0:03`, `0:03–0:10`, `0:10–0:22`, `0:22–0:30` beats with macro product camera & AI motion cues.
- **Platform & Tone Adapter (`platformToneAdapterPrompt`):** Adapts pacing between Instagram Reels, Paid Meta Ads, and YouTube Shorts.
- **CTA & Caption Pack (`ctaAndCaptionPrompt`):** First-person product sign-offs grounded in verified location, hours, and pricing/offers.

---

## 4. Tools Used
- **AI & Prompt Engineering:** ChatGPT, Claude, Google Gemini
- **AI Video / Lip-Sync / Editing Reference:** Runway, Pika Labs, CapCut (macro product animation, AI voiceover/lip-sync, dynamic captions)

---

## 5. Generated Video & Repository Structure
- **Generated UGC Video Output:** [outputs/Video/Sweet Ad.mp4](outputs/Video/Sweet%20Ad.mp4) — AI Talking-Product Sweet Shop Ad (*Kesar Heritage Mithai & Bakes*)
- `prompts/` — [ugc-prompt-templates.json](prompts/ugc-prompt-templates.json) & [UGC_PROMPT_SYSTEM.md](prompts/UGC_PROMPT_SYSTEM.md) (Master & Module prompts + variable schema)
- `outputs/` — [UGC_AD_CONTENT_PACK.md](outputs/UGC_AD_CONTENT_PACK.md), [ugc-ad-pack.json](outputs/ugc-ad-pack.json), [outputs/README.md](outputs/README.md), and `Video/Sweet Ad.mp4` (`5` local brands, `25` hooks, timed scripts, CTAs, captions)
- `docs/` — [LINKEDIN_AND_CLIENT_HANDOFF.md](docs/LINKEDIN_AND_CLIENT_HANDOFF.md) (Runway/Pika/CapCut No-Human video prompts + LinkedIn showcase) and [PE Task 2.txt](docs/PE%20Task%202.txt) (Assignment brief)
