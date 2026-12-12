# No-Human AI Talking-Product UGC Prompt System (`Task_2`)

This document defines our modular **No-Human AI Talking-Product UGC** prompt framework for **Instagram Reels**, **Paid Meta/Instagram Ads**, and **YouTube Shorts**.

Instead of putting human actors or influencers on camera, **the actual product becomes the AI-animated talking presenter** (e.g., a golden Motichoor Ladoo inside a sweet shop's glass counter, a handwoven silk saree speaking about its border, a single-origin coffee bag speaking about its grind, or a bound thesis report talking about skipping the Xerox queue).

---

## 1. Why No-Human AI Talking-Product Ads Work
1. **Instant Pattern Interrupt (`0:00–0:03`):** Viewers expect a talking face—seeing an expressive close-up of a real sweet, saree, or coffee cup speaking stops the scroll immediately.
2. **100% Product Focus:** Every frame highlights texture, freshness, packaging, and craft rather than a presenter's face.
3. **Zero Actor Dependency:** Local businesses can generate crisp product B-roll + AI lip-sync/voiceover using **Runway**, **Pika Labs**, and **CapCut** without hiring models.
4. **Strict Fact Grounding:** Never invents rupee prices, fake discounts, fake reviews, or unverified claims.

---

## 2. Dynamic Prompt Variable Schema

| Variable | Description |
| --- | --- |
| `{{business_name}}` | Verified local business name |
| `{{business_category}}` | Local category (Cafe, Sweet Shop, Saree Boutique, Salon, Xerox, etc.) |
| `{{business_location}}` | Neighbourhood / street address |
| `{{featured_offer_or_product}}` | Specific product or service spotlighted |
| `{{talking_product_persona}}` | The exact AI-animated item speaking (e.g., *"A morning-batch Kaju Katli diamond on a brass tray"*) |
| `{{target_customer}}` | Specific local viewer segment |
| `{{real_customer_pain_point}}` | Concrete everyday frustration solved |
| `{{usp}}` | Real differentiator |
| `{{verified_pricing_or_offer}}` | Real supplied price/offer (or `"Not provided"`) |
| `{{working_hours}}` | Verified operating hours |
| `{{contact_or_booking_action}}` | Exact next step (visit, WhatsApp, call, book) |
| `{{platform}}` | `Instagram Reels`, `Paid Meta/Instagram Ads`, or `YouTube Shorts` |
| `{{ad_framework}}` | `Problem -> Solution -> CTA`, `Hook -> Agitation -> Demo/Proof -> CTA`, or `POV/Object-Confession -> Honest Reveal -> CTA` |
| `{{creator_tone}}` | `Witty & Conversational`, `Warm & Prideful Craft`, or `Fast & Direct` |

---

## 3. Master Agency Prompt (Copy-Paste Ready for ChatGPT, Claude, Gemini)

```text
ROLE: You are a senior UGC Creative Strategist specializing in high-retention, NO-HUMAN AI Talking-Product video ads.

GOAL: Create an attention-grabbing {{platform}} ad pack for {{business_name}} ({{business_category}}) where ZERO real humans appear on camera. Instead, {{talking_product_persona}} is AI-animated to speak directly to the viewer in a natural, conversational, slightly witty first-person voice.

VERIFIED BRAND BRIEF:
- Business Name: {{business_name}}
- Category: {{business_category}}
- Location: {{business_location}}
- Featured Product / Service: {{featured_offer_or_product}}
- Talking AI Product Character: {{talking_product_persona}}
- Target Customer: {{target_customer}}
- Real Customer Pain Point: {{real_customer_pain_point}}
- Key Differentiator (USP): {{usp}}
- Verified Pricing / Offer (Use ONLY if provided): {{verified_pricing_or_offer}}
- Working Hours: {{working_hours}}
- Desired Customer Action: {{contact_or_booking_action}}
- Target Platform: {{platform}}
- Ad Framework: {{ad_framework}}
- Voice Tone: {{creator_tone}}

NON-NEGOTIABLE RULES:
1. NO HUMANS ON CAMERA: Every visual beat must feature macro/close-up shots of {{talking_product_persona}}, product textures, packaging, or store displays—zero human actors or models.
2. Write the spoken script in lively first-person from the product's perspective—never stiff corporate ad-speak, never use buzzwords like 'elevate', 'game-changer', or 'unleash'.
3. Use ONLY the verified details above. If pricing/offers say 'Not provided', do NOT invent prices or discounts.
4. Fit 20–30 seconds total with AI animation/lip-sync cues for Runway/Pika/CapCut.

DELIVERABLE OUTPUT:
1. 5 Distinct 0–3s Talking-Product Hooks (Relatable Problem, Curiosity, Object Confession/POV, Contrarian, Routine/Result).
2. Full Timed Script following {{ad_framework}}:
   - [0:00–0:03] Talking-Product Hook (Macro Product Shot + AI Animation Cue + Spoken Line + On-Screen Text)
   - [0:03–0:10] Pain Point / Comparison (Why ordinary alternatives disappoint)
   - [0:10–0:22] Close-Up Texture / Feature Proof ({{usp}})
   - [0:22–0:30] Honest Payoff + Clear CTA ({{contact_or_booking_action}})
3. 3 Conversion CTA Variations + Platform Caption + AI Video Generation Prompt (Runway/Pika).
```

---

## 4. Modular Sub-Prompts (`ugc-prompt-templates.json`)
- **Module 1 (`multiHookPrompt`):** Generates 5 distinct 3-second Talking-Product hooks for rapid A/B testing.
- **Module 2 (`frameworkScriptPrompt`):** Builds timed `24–30s` scripts (`Timestamp | Macro Product Shot & AI Motion Cue | On-Screen Text | Spoken Product Line`).
- **Module 3 (`platformToneAdapterPrompt`):** Re-cuts the script between **Instagram Reels**, **Paid Meta Ads**, and **YouTube Shorts** with zero human frames.
- **Module 4 (`ctaAndCaptionPrompt`):** Writes first-person spoken product CTAs, verified location/hours lines, captions, and pinned comment prompts.
