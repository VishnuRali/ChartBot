# CareBot — AI Mental Wellness Companion

A free, private, 24/7 AI mental wellness chatbot that listens without judgment, offers evidence-based coping strategies, tracks your mood, and supports 9 languages — with zero data storage.

**Live demo:** https://carebot-ai-mental-wellness-companion.vercel.app/
**Video demo:** https://youtu.be/iIEJoP1kHkI

---

## The problem

1 in 4 people will face a mental health crisis in their lifetime, yet most can't access support due to cost, stigma, or language barriers. CareBot removes all three.

## What it does

- **Listens without judgment** — empathetic, human-feeling conversations
- **Evidence-based support** — CBT techniques, breathing exercises, grounding strategies
- **Mood tracking** — a visual chart of your emotional journey through the session
- **Crisis-aware** — surfaces helplines and resources instantly when needed
- **9 languages** — English, French, Spanish, Arabic, Portuguese, Hindi, Kiswahili, Chinese, German
- **Zero data storage** — no accounts, no cookies, no logs. Close the tab and it's gone forever.

## How it's built

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript (no framework) |
| AI | Groq API |
| Hosting | Vercel |

No frameworks were used on the frontend to keep the app lightweight and fast, even on slow connections.

## Getting started locally

```bash
git clone https://github.com/<your-username>/carebot.git
cd carebot
```

Add your Groq API key as an environment variable:

```bash
GROQ_API_KEY=your_key_here
```

Then open `index.html` in your browser, or serve it locally:

```bash
npx serve .
```

## Project structure

```
carebot/
├── index.html        # Main app shell
├── style.css         # Styling
├── script.js         # Chat logic, API calls, mood tracking
└── README.md
```

## Challenges

Designing a system prompt that stays empathetic, safe, and culturally sensitive across 9 languages was the hardest part. Crisis detection needed careful tuning — sensitive enough to catch distress signals, measured enough not to alarm unnecessarily.

## What's next

- Voice input
- Offline PWA support
- Licensed therapist referral integration

## License

MIT

## Disclaimer

CareBot is not a replacement for professional mental health care. If you are in crisis, please contact a local emergency service or crisis helpline.
