# Kishu-Voice-Assistant
"A smart Python-based virtual voice assistant powered by Gemini AI, integrating real-time news retrieval, desktop automations, and speech-to-text capabilities."..... :-)
# Kishu: AI-Powered Virtual Voice Assistant 🎙️🤖

Kishu is a smart, desktop virtual assistant built using **Python**. It leverages cutting-edge speech recognition and AI to automate desktop tasks and provide interactive conversational responses.

## 🚀 Key Features
- **Voice Recognition:** Converts voice commands into executable script actions using Google Speech Recognition.
- **Gemini AI Integration:** Generates context-aware, short, and dynamic smart responses using `google-genai`.
- **Automations:** Opens critical workflow web links like GitHub, LinkedIn, Google, and YouTube via voice.
- **Live News Aggregator:** Fetches contemporary top headlines using external API requests directly onto the terminal.
- **Audio Output:** Seamless textual text-to-speech integration via `gTTS` and `pygame`.

## 🛠️ Tech Stack & Libraries
- **Language:** Python 3.13
- **AI Model:** Gemini 2.5 Flash
- **Core APIs:** Google GenAI SDK, NewsData API
- **Libraries:** `speech_recognition`, `pyttsx3`, `gTTS`, `pygame`, `requests`

## 🛡️ Security Implementation
- Kept configuration tokens, personal operational constraints, and external AI credential models completely safe using environment scope structures (`config.py`) coupled with programmatic repository deployment safety via `.gitignore`.
