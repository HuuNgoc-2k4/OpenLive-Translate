\# 🌐 OpenLive-Translate (AuraVoice)



!\[License](https://img.shields.io/badge/license-MIT-blue.svg)

!\[PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

!\[Status](https://img.shields.io/badge/status-active\_development-orange.svg)



\*\*An open-source, AI-driven real-time game translation and text-to-speech (TTS) pipeline designed to break down language barriers in interactive media.\*\*



---



\## 📖 The Vision

For non-English speakers, gaming and interactive software often present a steep language barrier. Current real-time translation tools typically rely on word-by-word dictionary lookups, completely stripping away context, slang, and emotional nuance. 



\*\*OpenLive-Translate\*\* aims to solve this by bridging modern Large Language Models (LLMs) with local Text-to-Speech (TTS) models. Our goal is to provide a fully contextual, sub-500ms translation experience with natural voice output for low-resource languages (e.g., Vietnamese).



\## ✨ Key Features

\* \*\*🧠 Context-Aware Translation:\*\* Utilizes advanced LLMs to understand the broader context of dialogues, slang, and idiomatic expressions rather than literal translations.

\* \*\*⚡ Ultra-Low Latency Pipeline:\*\* Optimized asynchronous processing to ensure translations and audio generation happen in near real-time.

\* \*\*🎙️ Seamless Local TTS Integration:\*\* Built-in support for integrating local, custom-trained acoustic models (such as VieNeu-TTS) to reduce API costs and improve voice naturalness.

\* \*\*🛠️ Highly Extensible:\*\* A modular architecture allowing the community to plug in different OCR engines, LLM providers (OpenAI, Anthropic), or TTS backends.



\## 🏗️ System Architecture (High-Level)

1\.  \*\*Text Extraction:\*\* Captures on-screen text via screen-hooking or ultra-fast OCR.

2\.  \*\*Contextual Engine (LLM):\*\* Injects the extracted text along with the recent conversation history into an LLM prompt to generate an accurate, context-aware localized string.

3\.  \*\*Acoustic Generation (TTS):\*\* Feeds the translated string into a local TTS model to generate a natural voice waveform.

4\.  \*\*Audio Overlay:\*\* Plays the generated audio back to the user seamlessly over the game's original audio.



\## 🚀 Getting Started

> \*\*Note:\*\* The project is currently in the active R\&D phase. The core translation pipeline is being heavily tested and benchmarked.



\### Prerequisites

\* Python 3.10+

\* An API Key from supported LLM providers (e.g., OpenAI API)

\* CUDA-compatible GPU (recommended for running local TTS models efficiently)



\### Installation (Draft)

```bash

git clone \[https://github.com/HuuNgoc-2k4/OpenLive-Translate.git](https://github.com/HuuNgoc-2k4/OpenLive-Translate.git)

cd OpenLive-Translate

pip install -r requirements.txt

