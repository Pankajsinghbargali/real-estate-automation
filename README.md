# 🏡 Real Estate Automation — Sell Homes While You Sleep 😴➡️🔑

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) ![n8n Workflows](https://img.shields.io/badge/n8n_Workflows-4-orange)

> **Leads aate hain aadhi raat ko bhi. Jawab bhi aadhi raat ko milna chahiye.** ⚡

Ye repo ek **complete, ready-to-use automation system** hai real estate ke liye — WhatsApp flows, call scripts, listing verification, photo standards, import-ready n8n workflows aur AI skills — sab kuch ek jagah, taaki koi lead miss na ho, koi follow-up bhool na jaye, aur koi listing bina verify hue publish na ho. ✅

Built for **high-ticket property sales in India** 🇮🇳 (Gurgaon / NCR), jahan buyers Hindi aur English dono me baat karte hain, WhatsApp par jeete hain, aur site visit hi asal conversion hai. 🏙️

---

## 🤔 Ye Kya Hai?

Ek practical playbook + toolkit jo ek real estate lead ke poore safar ko cover karta hai:

📩 **Lead aaya** → 💬 **WhatsApp par turant jawab** → 📞 **Call par qualify** → 🏠 **Site visit book** → 🔔 **Reminders** → 📋 **Verified listing** → 🤝 **Follow-up jab tak deal band na ho**

Har flow step-by-step likha hai, ready-to-send Hinglish message templates ke saath. Har workflow import karke chalaya ja sakta hai. Har rule ke peeche research hai — sources ke saath, aur jo verify nahi hua wo clearly **UNVERIFIED** mark hai. Koi hava-baazi nahi. 🎯

## 👥 Kiske Liye Hai?

- 🏢 **Real estate teams & channel partners** jo leads to sambhalte hain par follow-up me haar jate hain
- 📈 **Real estate marketers** jo Meta / Google Ads chalate hain aur lead ke baad ka system banana chahte hain
- 🧑‍💼 **Solo agents & small firms** jinhe bina badi team ke enterprise-jaisa discipline chahiye
- 🤖 **Automation builders** jo n8n + WhatsApp Business API par real-estate use cases banana chahte hain

## 📦 Repo Me Kya-Kya Hai?

| Path | Kya milega |
|---|---|
| 📚 `docs/research.md` | Researched best practices with sources — WhatsApp policy, RERA rules, call consent, lead scoring; verified vs assumed clearly marked |
| 💬 `flows/whatsapp-flows.md` | Full WhatsApp flows: welcome, lead capture, project enquiry, brochure share, site-visit booking + reminders, Day 1/3/7 follow-ups, 30/60/90-day re-engagement, opt-out rules — ready Hinglish templates ke saath |
| 📞 `flows/call-flows.md` | Inbound script, IVR tree, missed-call callback, qualification script, visit confirmation, post-visit follow-up, honest objection handling |
| ✅ `flows/listing-verification.md` | Listing creation + RERA/document verification system — status flags, price cross-checks, aur kya publish block karta hai |
| 📸 `flows/image-standards.md` | Property photo standards — shot lists, technical rules, aur AI enhancement ki sakht seema (jo hai wahi dikhega, kuch banaya nahi jayega) |
| ⚙️ `workflows/` | 4 import-ready n8n workflow JSONs — Meta lead → WhatsApp + CRM, website enquiry → WhatsApp + Sheets, site-visit reminders, daily follow-up digest (details: `workflows/README.md`) |
| 🧠 `skills/` | 3 Muse skills — `real-estate-whatsapp`, `real-estate-calls`, `real-estate-listing-verification` |
| 🛠️ `tools/TOOLS.md` | 16 recommended tools for India — WhatsApp providers, call tracking, CRM, listing portals, scheduling, payments — prices checked 7 Dec 2026, sources ke saath |

## 🚀 Kaise Use Kare?

1. 📖 **Pehle research padho** — `docs/research.md` samjhayega ki har rule kyun hai (WhatsApp ka 24-hour window, template approval, RERA ad rules).
2. 📋 **Flows ko SOP banao** — `flows/` ki files apni team ke daily kaam me lagao; templates me `{{project_name}}`, `{{price}}`, `{{rera_no}}` jaise placeholders me asal details sirf official documents se bharo.
3. ⚙️ **Workflows import karo** — n8n me JSON import karo, `workflows/README.md` ke hisaab se placeholders (WABA phone number ID, Meta token, CRM credentials) bharo, **pehle apne number par test karo**, phir live karo.
4. 🧠 **Skills install karo** — koi bhi `skills/` folder apne `~/workspace/custom-skills/` me copy karo, aur Muse tumhare liye yehi playbook follow karega.
5. 🛠️ **Tools chuno** — `tools/TOOLS.md` me budget ke hisaab se WhatsApp provider, call tracking aur CRM ki recommendations hain.

## 🔧 Setup Requirements

- 📱 **WhatsApp Business Account (WABA)** — approved number + Meta Business Manager me approved message templates (bina approved template, business-initiated messages nahi jayenge)
- 🧩 **Meta app** — Lead Ads aur WhatsApp Cloud API ke liye
- 🗂️ **CRM** — HubSpot ya Zoho CRM account (dono ke free tiers se shuruaat ho sakti hai)
- 📊 **Google account** — Sheets ke liye (lead log + follow-up digest)
- 🔀 **n8n instance** — self-hosted ya cloud
- ☎️ *(Optional)* **Call provider** — virtual numbers, IVR aur recording ke liye (recommendations `tools/TOOLS.md` me)

## ⚠️ Honest Limits — Pehle Padho

- 📝 Message templates ko pehle Meta se **approve** karana padta hai; approval ke bina flow live nahi hoga.
- ⏰ Free-form WhatsApp messages sirf **24-hour service window** me ja sakte hain; bahar sirf approved templates.
- 🏛️ RERA numbers, prices aur project details **hamesha official documents se** aayenge — is repo ke placeholders asal data nahi hain.
- 🎙️ Call recording ke liye caller ko announce karna best practice hai; ye repo legal advice nahi deta.
- 🔐 Is repo me **koi credential, API key ya token nahi hai** — workflows me sirf placeholders hain.
- 🧪 Har workflow ko pehle **apne khud ke number par test** karo, phir customers par chalao.

---

## 🔗 Related Repositories

- **[marketing-skills-for-marketers](https://github.com/Pankajsinghbargali/marketing-skills-for-marketers)** — 81 original marketing skills for AI agents: SEO, ads, CRO, copy, analytics, automation.
- **[social-media-automation](https://github.com/Pankajsinghbargali/social-media-automation)** — social media automation: playbooks, tools, n8n workflows for Instagram, LinkedIn, Facebook, YouTube, X.
- **[automations-for-marketers](https://github.com/Pankajsinghbargali/automations-for-marketers)** — the complete automation knowledge hub for marketers: ad publishing, dashboards, AI agents, voice agents.
- **[ai-in-marketing](https://github.com/Pankajsinghbargali/ai-in-marketing)** — AI in marketing — AI tools, agents and AI-first workflows for marketers.
- **[marketing-ecosystem](https://github.com/Pankajsinghbargali/marketing-ecosystem)** — the hub that routes every marketing task to the right repo, skill and tool in this family.

Ye chhah repos ek hi family hain — skills, real estate, social media, automation, AI in marketing aur ecosystem hub — ek jagah seekho, dusri jagah apply karo. 🔗

---

<p align="center">
  <img src="https://media.giphy.com/media/1xVhhfrZNVv2AEaYF6/200w.gif" width="220" alt="Celebration — huge shoutout to my brothers"/>
</p>

> 🙌 Huge Shoutout to My Brothers — [Bharat Singh](https://github.com/imbharat420) & [Techh Jork](https://github.com/techhjork) — the tech brains behind the scenes who patiently explain every tech bit to me and helped make all of this happen. Go follow them! ⭐

---

## ⭐ Pasand Aaya? Ye Karo 👇

- ⭐ **Star this repo** — taaki aur real estate teams tak ye system pahunche
- 👀 **Follow [@Pankajsinghbargali](https://github.com/Pankajsinghbargali)** — aur marketing + automation repos ke liye
- 🌐 **Bargali AI** — meri performance marketing & growth studio: [bargali.ai.studio](https://bargali.ai.studio)
- 💬 **Enquiry ke liye WhatsApp karo** — [wa.me/918607745499](https://wa.me/918607745499) (real estate marketing / automation help ke liye)

---

### 👨‍💼 Built by

**Pankaj Singh** — Performance & Growth Marketer since 2018 | Meta & Google Ads | Luxury Real Estate, Travel & B2B | Founder, **Bargali AI**

*Made with research, discipline, aur bahut saari chai ☕ — December 2026, India 🇮🇳*
