# Stage 14 · Multimodal AI: Vision, Audio and Generation

> **Phase:** Production and Specialisation · **Time:** 2-4 weeks (30-50 h) · **Prerequisites:** Stages 05 and 07.

[⬅ Back to the roadmap](../README.md)

Modern models see, hear and speak. Learn how vision-language models, speech recognition, text-to-speech and diffusion models work, and how to build real-time voice agents and document understanding pipelines.

## 🎯 Goals

By the end of this stage you should be able to:

- Use vision-language models for image, document and video understanding
- Build speech pipelines with speech-to-text and text-to-speech, including real-time voice
- Understand diffusion and other generative image models at a practical level
- Design multimodal RAG over images, PDFs and tables

## 🧩 Key concepts

| Area | What to learn |
|---|---|
| **Vision** | CNNs to vision transformers, CLIP and contrastive learning, VLMs, OCR and document AI |
| **Audio** | speech recognition (Whisper), text-to-speech, voice activity detection, latency budgets |
| **Real-time** | streaming audio, WebRTC, turn-taking, interruptions in voice agents |
| **Generation** | diffusion models, text-to-image, image editing, video generation basics |
| **Multimodal RAG** | embedding images and text together, layout-aware PDF parsing |

## 📚 Resources

Free resources come first. Paid ones are marked; many have free audit options or companion material. Time estimates are rough guides for a focused learner.

| # | Resource | Type | Cost | Time | Why it is here |
|---|---|---|---|---|---|
| 1 | [Hugging Face Computer Vision Course](https://huggingface.co/learn/computer-vision-course) | Course | Free | 20 h | From CNNs to vision transformers and multimodal models. |
| 2 | [Hugging Face Audio Course](https://huggingface.co/learn/audio-course) | Course | Free | 15 h | Speech recognition, audio classification and TTS with transformers. |
| 3 | [Hugging Face Diffusion Models Class](https://github.com/huggingface/diffusion-models-class) | Course | Free | 10 h | Theory and practice of image generation. |
| 4 | [Diffusers documentation](https://huggingface.co/docs/diffusers/index) | Docs | Free | 3 h | State-of-the-art diffusion pipelines. |
| 5 | [Multimodality and Large Multimodal Models (Chip Huyen)](https://huyenchip.com/2023/10/10/multimodal.html) | Article | Free | 1.5 h | How CLIP, Flamingo and LMMs work. |
| 6 | [Learning Transferable Visual Models From Natural Language Supervision (CLIP)](https://arxiv.org/abs/2103.00020) | Paper | Free | 2 h | The image-text model behind modern multimodal search. |
| 7 | [Whisper (OpenAI)](https://github.com/openai/whisper) | Model | Free | 1 h | Open speech recognition you can run locally. |
| 8 | [Gemini API: image understanding](https://aistudio.google.com/docs/image-understanding) | Docs | Free tier | 1 h | Vision, documents and video input through an API. |
| 9 | [OpenAI images and vision guide](https://developers.openai.com/api/docs/guides/images-vision) | Docs | Free | 1 h | Image input and generation through the API. |
| 10 | [Pipecat](https://docs.pipecat.ai/) | Library | Free | 3 h | Open-source framework for real-time voice and multimodal agents. |

**Suggested order:** work through the first two or three resources in the table, then dip into the rest as reference material while you build the projects below.

## 🛠️ Hands-on projects

Build at least the **Core** project before moving on. Put each one in a public repository with a README explaining what you built and what you learned.

| Level | Project |
|---|---|
| **Starter** | Receipt reader: extract structured data from photos of receipts with a VLM. |
| **Core** | A voice assistant that transcribes speech, answers with your RAG app and speaks back. |
| **Stretch** | Multimodal search over a photo collection using CLIP-style embeddings. |

## ✅ Checklist

Tick these off (fork this repo and edit the file, or copy them into your own notes):

- [ ] I have built an app that takes image input
- [ ] I understand the latency budget of a voice agent
- [ ] I can explain how CLIP connects images and text
- [ ] I can parse a complex PDF with tables and images

---

[⬅ Stage 13: Security, Safety and Responsible AI](13-security-and-responsible-ai.md) · [🗺️ Roadmap](../README.md) · [Stage 15: Portfolio, Career and Interviews ➡](15-portfolio-and-career.md)

Found a broken link or know a better resource? [Open an issue](https://github.com/Princesso/ai-engineer-roadmap/issues/new/choose) or read the [contributing guide](../CONTRIBUTING.md).
