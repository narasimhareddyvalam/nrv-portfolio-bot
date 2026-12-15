# NRV Bot: a conversational portfolio chatbot

**A personality-driven chatbot that turns my resume into a guided, adventure-themed conversation.**

Visitors chat their way through my projects, work experience, certifications and contact details instead of scrolling a static page. Built in **Voiceflow**.

🎥 **Demo video:** [Releases → NRV Bot Demo Video](https://github.com/narasimhareddyvalam/nrv-portfolio-bot/releases/tag/v1.0.0)

---

## Conversation flow

![NRV Bot conversation flow](docs/conversation-flow.png)

*Full-size version: [docs/NRV-Bot-Workflow.pdf](docs/NRV-Bot-Workflow.pdf)*

```mermaid
flowchart LR
    W[Welcome<br/>capture first name] --> M[Main menu]
    M --> I{Intent capture<br/>buttons or typed text}
    I --> P[Projects]
    I --> E[Work experience]
    I --> C[Certifications]
    I --> K[Contact<br/>LinkedIn QR + email]
    I -. not understood .-> F[Fallback message] --> I
    P & E & C & K --> Q{Keep exploring?}
    Q -- Yes --> M
    Q -- No --> G[Goodbye]
```

## How it works

| Part | What it does |
|---|---|
| **Personalization** | The bot asks for the visitor's first name, stores it in `{username}` and uses it all through the conversation |
| **Global intent recognition** | Four custom intents (`see_projects`, `work_experience`, `certifications`, `contact_me`), each with synonyms and phrase variants, so "show projects" or "tell me about your experience" both work |
| **Two ways to answer** | Visitors can click buttons or type freely, and both go through the same intents |
| **Modular sections** | Each section has a themed intro, content cards, then a yes/no choice to return to the menu or finish |
| **Fallback** | Unrecognized input gets: *"Oops! My brain glitched for a second… You can ask me about Projects, Work Experience, Certifications, or say 'menu' to start over."* |
| **No-reply reprompt** | After 5 seconds of silence, the bot nudges the visitor with suggestions |
| **Clean exits** | "No" at any point leads to a friendly goodbye, with no dead ends or loops |

## Design choices

- **One theme throughout:** an explorer or adventure voice ("Pick your path, adventurer!") makes a resume feel like a journey
- **Central intent handling:** one global intent block instead of separate checks in every section, so it's easier to maintain and extend
- **Always a way back:** every section ends with "keep exploring?", so users never get stuck

## Repository contents

```
nrv-portfolio-bot/
├── README.md
└── docs/
    ├── conversation-flow.png        flow diagram (shown above)
    ├── NRV-Bot-Workflow.pdf         full-size flow diagram
    └── NRV-Bot-Documentation.pdf    conversation logic, error handling and UX notes
```

The bot itself runs on Voiceflow, a no-code platform, so this repository holds its design and documentation, not source code.

## Built with

[Voiceflow](https://www.voiceflow.com/), using intent recognition, capture blocks, conditional logic and reprompts

## Contact

[LinkedIn](https://www.linkedin.com/in/narasimha-reddy-valam-739b54289/)
