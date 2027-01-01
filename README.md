# InnerFlow

### For the life you're living, and the life you want to create.

InnerFlow is a personal life-management and self-development application designed to help people understand themselves, organise their lives, build healthier habits, and make meaningful progress.

It brings practical life organisation, personal reflection, mindfulness, and AI-powered conversation together in one private, approachable space.

**Live Application:** https://innerflow.pages.dev

---

## 🌱 What is InnerFlow?

Life doesn't happen in separate boxes. Our finances affect our wellbeing. Our relationships influence our decisions. Our past shapes how we approach the future.

InnerFlow recognises these connections.

Rather than focusing on a single area of life, it gives users a place to organise different aspects of their lives, reflect on personal patterns, and work towards the life they want to create.

The experience is designed to feel approachable, thoughtful, and easy to navigate without overwhelming the user.

---

## ✨ Features

### Personal Life Organisation

InnerFlow brings different areas of life into one connected environment:

- **Money:** Personal financial organisation and money-related planning.
- **Home:** Household organisation and everyday responsibilities.
- **Goals:** Personal goals, milestones, and progress.
- **Health:** Health-related organisation and personal wellbeing.
- **Faith:** Space for spiritual reflection and personal practice.
- **Career:** Career development and professional priorities.
- **Relationships:** Reflection and organisation around personal relationships.
- **Roots & Patterns:** Explore experiences, personal history, and recurring patterns.
- **Practice:** Personal development activities and everyday practices.

### AI Companion

InnerFlow includes an AI-powered Companion designed to provide a space for natural, thoughtful conversation.

The Companion helps users:

- Explore thoughts and feelings.
- Reflect on personal experiences.
- Think through decisions.
- Explore mindfulness and personal growth.
- Discuss relationships, habits, and everyday challenges.
- Consider different perspectives and possibilities.

The Companion uses **Meta Llama 3.3 70B Instruct**, powered by Cloudflare Workers AI.

It is a genuine language-model integration, not simply a collection of prewritten responses.

### Personalisation

- Personal onboarding experience.
- Individual priorities and strengths.
- Personal qualities and habits.
- Customisable appearance.
- Personal currency and country settings.
- Reminders and nudges.
- Personal progress and reflection.

### Practical Tools

- Financial calculations and forecasts.
- Goal and progress tracking.
- Habit tracking.
- Interactive timers.
- Decision-making support.
- Personal reflection exercises.
- Export and sharing functionality.

---

## 🧠 AI Technology

The AI Companion is powered by:

- **Model:** Meta Llama 3.3 70B Instruct FP8 Fast.
- **AI Infrastructure:** Cloudflare Workers AI.
- **Backend:** Cloudflare Workers.
- **Authentication:** Firebase Authentication.
- **Authorisation:** Firebase ID token verification.

The application communicates with the Companion through a dedicated Cloudflare Worker.

The Worker validates authenticated requests before processing conversations.

The AI service requires a configured Workers AI binding named `AI`.

When the AI service is unavailable, the application can fall back to its built-in guided conversation experience.

---

## 🔐 Privacy and Security

InnerFlow uses Firebase Authentication and Cloud Firestore to support individual user accounts and cloud-based personal data.

Security measures include:

- Email and password authentication.
- Individual user accounts.
- Firestore security rules restricting access to each user's own records.
- Authenticated requests to the AI Companion.
- Firebase token verification by the Companion Worker.
- CORS restrictions for the authorised application domain.
- On-device functionality where supported.

Users should keep their login credentials private.

InnerFlow is a personal organisation and reflection tool. It is not a substitute for professional medical, psychological, financial, or legal advice.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React | User interface |
| TypeScript | Application logic |
| Firebase Authentication | User accounts |
| Cloud Firestore | Cloud database |
| Cloudflare Pages | Application hosting |
| Cloudflare Workers | Backend and AI integration |
| Cloudflare Workers AI | AI Companion |
| Meta Llama 3.3 | Language model |
| CSS | Application styling |

---
Copyright Cindy Swigelaar
