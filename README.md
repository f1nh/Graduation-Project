# AI Personal Assistant — Graduation Project

**Controlling a computer and an Arduino through a voice and Telegram assistant powered by a neural network.**

Bachelor's graduation project in Software Engineering (2023). It won the **Promising Projects Award** at the Eastern Province level.

## What it does

- **Understands commands** with a neural network that classifies what the user means (intent classification), so the same request can be phrased in different ways.
- **Listens and speaks:** takes voice commands through the microphone and answers out loud.
- **Runs skills:** greets by time of day, reads short Wikipedia summaries, opens the browser, and creates a new project folder and opens it in VS Code.
- **Controls hardware:** switches LEDs on an Arduino through the Firmata protocol.
- **Works remotely:** a Telegram bot accepts commands such as `/green_on`, `/yellow_off` and `/lights` and reports back.

## How it works

1. **Training (`brain.py`):** sentences from an intents file are tokenized and lemmatized with NLTK and turned into bag-of-words vectors. A Keras network (Dense 128 → Dense 64 → softmax, with dropout) is trained to map each sentence to an intent, then saved as `jarvis_model.h5`.
2. **Assistant (`main.py`):** speech is converted to text, the model predicts the intent, and the matching skill runs. Replies are spoken with a text-to-speech engine.
3. **Remote control (`telegram.py`):** a Telegram bot maps commands to Arduino pins and computer actions.

## Tech stack

Python · TensorFlow / Keras · NLTK · SpeechRecognition · pyttsx3 · pyFirmata · pyTelegramBotAPI · Arduino

## Note

This is the project as submitted in 2023. The intents file and the bot token (`config.py`) are not included, so it does not run as-is.
