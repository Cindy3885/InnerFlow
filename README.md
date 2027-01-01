# InnerFlow

### For the life you're living, and the life you want to create.

InnerFlow is a personal life-management and self-development application designed to help people understand themselves, organise their lives, build healthier habits, and make meaningful progress.

It brings practical life organisation, personal reflection, mindfulness, personal development and AI-powered conversation together in one private, approachable space.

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

InnerFlow includes an AI-powered Companion designed to provide a space for natural, thoughtful and meaningful conversation.

The Companion helps users:

- Explore thoughts and feelings.
- Reflect on personal experiences.
- Think through decisions.
- Explore mindfulness and personal growth.
- Discuss relationships, habits and everyday challenges.
- Consider different perspectives and possibilities.
- Develop greater self-awareness and personal understanding.

**The Companion is more than its underlying AI model.**

Meta Llama 3.3 70B Instruct provides the underlying language-generation and reasoning capabilities. However, the Companion's personality, conversational approach, behavioural principles and guidance style have been deliberately developed through extensive prompt engineering and human-directed design.

Its design draws inspiration from a range of philosophical traditions, influential thinkers, psychological perspectives and approaches to personal development.

These influences include:

**Philosophy and mindfulness**

- Taoism.
- Alan Watts.
- Eckhart Tolle.
- Michael A. Singer.
- Thich Nhat Hanh.
- Pema Chödrön.
- Marcus Aurelius.
- Jiddu Krishnamurti.
- Rumi.

**Psychology and human understanding**

- Carl Jung.
- Viktor Frankl.

**Personal development**

- Selected concepts associated with Joe Dispenza, approached with critical consideration.

These influences help shape the Companion's approach to self-awareness, acceptance, emotional understanding, relationships, mindfulness, personal responsibility and meaningful change.

The intention is not to imitate these individuals, reproduce their personalities or simply repeat their teachings. Instead, selected ideas and perspectives inform an original conversational identity developed specifically for InnerFlow.

The Companion is designed to be:

- Warm, thoughtful and emotionally perceptive.
- Honest, direct and occasionally witty.
- Supportive without offering empty reassurance.
- Willing to challenge assumptions respectfully.
- Philosophically informed without being preachy.
- Practical, grounded and relevant to everyday life.

Its purpose is to encourage deeper thinking, personal reflection, new perspectives and independent decision-making rather than create dependency on an AI system.

**The language model provides the underlying technology. The Companion's identity, personality and conversational approach are the result of deliberate human design.**

The individuals and traditions referenced are sources of inspiration only. InnerFlow is independently developed and is not affiliated with, endorsed by or representative of these individuals or traditions.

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

## 🧠 AI Technology and Companion Design

InnerFlow separates its underlying AI infrastructure from its deliberately designed Companion experience.

### Underlying AI Technology

- **Model:** Meta Llama 3.3 70B Instruct FP8 Fast.
- **AI Infrastructure:** Cloudflare Workers AI.
- **Backend:** Cloudflare Workers.

### Companion Design

- Custom-developed personality and behavioural instructions.
- Carefully structured system prompts.
- Philosophical and psychological inspiration.
- Conversational principles focused on reflection, awareness and practical personal growth.
- Guidance designed to encourage independent thinking.
- Safety boundaries intended to avoid diagnosis, harmful guidance and false certainty.

The language model generates the conversations, while the application's custom instructions guide how the Companion communicates, approaches questions and responds to different situations.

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

InnerFlow is a personal organisation and reflection tool. It is not a substitute for professional medical, psychological, financial or legal advice.

AI-generated responses may be inaccurate or incomplete. Users should exercise their own judgement and seek appropriate professional assistance when needed.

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
| Cloudflare Workers AI | AI Companion infrastructure |
| Meta Llama 3.3 | Underlying language model |
| CSS | Application styling |

---

## 💡 Project Philosophy

InnerFlow was created around a simple idea:

Personal growth isn't about becoming someone else. It's about understanding yourself, recognising your patterns, making conscious choices and gradually building a life that feels more aligned with who you want to be.

Technology should support that process, not replace human judgement, personal responsibility or genuine human connection.

InnerFlow aims to bring practical tools, thoughtful guidance and personal development into one connected experience.

---

## 👩‍💻 Developer

**Independently developed by Cindy Swigelaar.**

InnerFlow represents an independent software development project combining application engineering, AI integration, prompt engineering, conversational design and personal development concepts.

Copyright © Cindy Swigelaar.
