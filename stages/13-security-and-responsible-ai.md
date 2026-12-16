# Stage 13 · Security, Safety and Responsible AI

> **Phase:** Production and Specialisation · **Time:** 1-2 weeks (15-25 h) · **Prerequisites:** Stages 08 and 09.

[⬅ Back to the roadmap](../README.md)

LLM applications introduce new attack surfaces: prompt injection, data exfiltration through tools, insecure output handling and supply-chain risks. Responsible AI also covers privacy, bias, transparency and regulation. Build these into your designs from day one, not as an afterthought.

## 🎯 Goals

By the end of this stage you should be able to:

- Identify the OWASP LLM risks in your own applications
- Defend against direct and indirect prompt injection, especially in agents with tools
- Apply guardrails, least privilege, sandboxing and human approval for risky actions
- Understand privacy, bias, transparency and the main regulations and risk frameworks

## 🧩 Key concepts

| Area | What to learn |
|---|---|
| **Threats** | prompt injection (direct and indirect), jailbreaks, data leakage, insecure output handling, excessive agency |
| **Defences** | least-privilege tools, sandboxing, input/output filtering, guardrail models, isolation patterns |
| **Red teaming** | manual and automated adversarial testing, vulnerability scanners |
| **Privacy** | PII handling, data retention, training on user data, consent |
| **Responsible AI** | fairness and bias, transparency, model and system cards, human oversight |
| **Governance** | EU AI Act, NIST AI RMF, internal policies and audits |

## 📚 Resources

Free resources come first. Paid ones are marked; many have free audit options or companion material. Time estimates are rough guides for a focused learner.

| # | Resource | Type | Cost | Time | Why it is here |
|---|---|---|---|---|---|
| 1 | [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) | Guide | Free | 2 h | The industry checklist of LLM application risks. |
| 2 | [Prompt injection series (Simon Willison)](https://simonwillison.net/series/prompt-injection/) | Articles | Free | 3 h | The best ongoing writing on prompt injection and the lethal trifecta. |
| 3 | [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/abs/2506.08837) | Paper | Free | 2 h | Concrete architectures that limit what an injected agent can do. |
| 4 | [Gandalf (Lakera)](https://gandalf.lakera.ai/baseline) | Game | Free | 1 h | Learn prompt injection by attacking a model. |
| 5 | [MITRE ATLAS](https://atlas.mitre.org/) | Framework | Free | 2 h | Adversary tactics and techniques against AI systems. |
| 6 | [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) | Framework | Free | 3 h | A widely used framework for AI risk governance. |
| 7 | [EU Artificial Intelligence Act explorer](https://artificialintelligenceact.eu/) | Reference | Free | 2 h | Read and navigate the EU AI Act. |
| 8 | [Secure AI Framework (Google SAIF)](https://saif.google/) | Framework | Free | 1 h | Security controls for the AI lifecycle. |
| 9 | [garak (NVIDIA)](https://github.com/NVIDIA/garak) | Tool | Free | 2 h | LLM vulnerability scanner. |
| 10 | [PurpleLlama (Meta)](https://github.com/meta-llama/PurpleLlama) | Tool | Free | 2 h | Llama Guard, Prompt Guard and CyberSecEval safeguards. |
| 11 | [NeMo Guardrails (NVIDIA)](https://github.com/NVIDIA-NeMo/Guardrails) | Library | Free | 2 h | Programmable input, output and dialogue rails. |

**Suggested order:** work through the first two or three resources in the table, then dip into the rest as reference material while you build the projects below.
