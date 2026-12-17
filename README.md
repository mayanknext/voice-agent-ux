# Voice Agent UX

**A design and research playbook for multilingual voice AI agents, shaped by building agents that work across Indian languages.**

Voice agents fail in ways that screens never do. Users can't scan, they code-switch mid-sentence, they interrupt, and silence becomes ambiguous. This playbook covers how to design, research and evaluate voice agents that people trust and finish tasks with.

> Author: **Mayank Tiwari** — Research × AI × Design leader

---

## Design pillars

| Pillar | What it covers |
|---|---|
| **Conversation design** | Openers, turn-taking, confirmations, recovery from mishearing |
| **Multilingual & code-switching** | Hinglish and mixed-language input, script-agnostic intents, culturally appropriate politeness |
| **Trust & disclosure** | Telling users they're talking to an AI, consent, and data reassurance |
| **Escalation** | Confidence thresholds and a warm transfer to a human that carries context |
| **Latency & silence** | Filler strategies, barge-in handling, timeout design |
| **Accessibility** | Low-literacy users, noisy environments, feature phones |

## Research methods for voice

- **Wizard-of-Oz tests** before you build the agent
- **Call-log analysis:** drop-off points, repeat requests, escalation triggers
- **Task-success studies** in the user's own language and setting
- **Synthetic caller simulations**, then human validation ([S2V](https://github.com/mayanknext/synthetic-to-validated))

## Evaluation scorecard

| Metric | Question it answers |
|---|---|
| Task completion rate | Did the user get it done? |
| Turns to completion | How efficient was the conversation? |
| Misrecognition recovery rate | Did the agent recover when it misunderstood? |
| Escalation appropriateness | Did it hand off at the right moment? |
| Perceived trust (post-call) | Would the user use it again? |

## Roadmap

- [ ] `patterns/`: voice conversation patterns and anti-patterns
- [ ] `multilingual/`: language-specific guidance for Hindi, Marathi, Tamil, Telugu, Bengali and others
- [ ] `research-kit/`: test scripts, consent templates and a call-log coding frame
- [ ] `eval/`: scorecard template

## Related

[human-ai-patterns](https://github.com/mayanknext/human-ai-patterns) · [awesome-ai-ux-research](https://github.com/mayanknext/awesome-ai-ux-research) · [mayanktiwari.space](https://mayanktiwari.space)

## License

CC BY 4.0
