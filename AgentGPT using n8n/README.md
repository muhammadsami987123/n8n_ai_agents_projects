# AgentGPT

AgentGPT is a multi-agent chatbot built with **n8n**. It combines multiple specialized AI agents into a single conversational assistant — similar to ChatGPT, but with modular agent handoffs.

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)](https://github.com/your-repo) [![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

---

## 📖 Table of Contents

- [Features](#-features)
- [How It Works](#-how-it-works)
- [Tech Stack](#-tech-stack)
- [Setup](#-setup)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🚀 Features

AgentGPT includes the following specialized agents:

- **WeatherAgent**: Get live weather updates.
- **TranslatorAgent**: Translate text between languages.
- **VoiceNoteAgent**: Transcribe and summarize voice notes.
- **MindMapDiagramAgent**: Generate structured mind maps from ideas.
- **ImageAgent**: Create AI-generated images from text prompts.
- **TextToSpeechAgent**: Convert text into natural-sounding speech.
- **FinalAgent**: Refine responses into clear, human-friendly language.

---

## 🛠 How It Works

1. The user sends a message (text, voice, or request).
2. **AgentGPT** determines which specialized agent should handle the task.
3. The selected agent processes the input.
4. The **FinalAgent** refines the output into natural, human-style text.
5. The result is returned — as text, speech, or an image.

```mermaid
flowchart TD
    A[User Input] --> B[AgentGPT Router]
    B -->|Weather| C[WeatherAgent]
    B -->|Translate| D[TranslatorAgent]
    B -->|Voice Note| E[VoiceNoteAgent]
    B -->|Mind Map| F[MindMapDiagramAgent]
    B -->|Image| G[ImageAgent]
    B -->|Speech| H[TextToSpeechAgent]
    C & D & E & F & G & H --> I[FinalAgent]
    I --> J[User Output]
```

---

## 📊 Workflow Diagram

Below is the visual representation of the AgentGPT workflow:

![AgentGPT Workflow](/AgentGPT_Workflow.png)

This diagram illustrates how user input is routed through various agents to produce the final output.

---

## ⚡ Tech Stack

- [n8n](https://n8n.io/) (automation + AI Agent Orchestration)
- OpenAI (text, image, TTS models)
- Whisper / TTS for audio
- Mermaid for diagrams

---

## 📦 Setup

Follow these steps to set up AgentGPT:

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/your-repo/AgentGPT.git
   ```

2. **Import Workflow**:
   Import the n8n workflow JSON file into your n8n instance.

3. **Add API Keys**:
   Add your API keys (OpenAI, weather API, etc.) to n8n credentials.

4. **Run the Workflow**:
   Start the workflow and begin chatting with **AgentGPT**.

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Submit a pull request with a detailed description of your changes.

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).

---
