# Jarvis

**A personal AI assistant in the style of JARVIS from the Iron Man films.** Chat with it in the browser, and it answers in a polished British voice, calls you "Sir", keeps it short and has opinions when you ask for them.

Built with [Streamlit](https://streamlit.io/) and Google's Gemini API, with spoken replies through gTTS. Still in alpha (the app calls itself *Alpha Version 2.4.1*).

![Jarvis home screen](docs/screenshot.png)

## What it does

- **Chat** with Jarvis in a normal chat window. Every message you send gets " Jarvis" added to the end, and the conversation starts from a short prompt that sets up the personality (British, witty, short answers, addresses you as Sir).
- **Speaks its replies** in a British English voice (gTTS with the `co.uk` accent). Untick *Would you like JARVIS to speak?* in the sidebar for faster, silent replies.
- **Alarms and reminders:** type a message with "alarm" or "remind" and a time such as `set an alarm for 1730`. Jarvis waits until that time and then tells you the alarm has rung.
- **Login:** each person signs in with their own username and password (streamlit-authenticator), and the sidebar greets them by name.
- **Customize page:** tell Jarvis something about yourself in up to 200 characters. It is saved to `user_data.txt`.
- **Offline message:** if Gemini can't be reached, Jarvis apologises instead of crashing.

## Run it

Needs **Python 3.11** (the pinned pandas 1.5.3 has no ready-made install for 3.12 or newer) and a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/Sonic-Joshh/Jarvis.git
cd Jarvis
python3.11 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # then fill in your own values
streamlit run Home.py
```

It opens at http://localhost:8501. Sign in with one of the logins from your `.env`.

## Settings (`.env`)

Secrets live in a local `.env` file, which git ignores. Copy [`.env.example`](.env.example) and fill it in:

| Variable | What it is |
|---|---|
| `GEMINI_API_KEY` | Your Gemini API key |
| `JARVIS_USERS` | Logins, as `username:Display Name:password`. Separate several with commas: `admin:Tony:pw1,pepper:Pepper:pw2` |

Never commit `.env`, `credentials.json` or any key file.

To change Jarvis's personality, edit the `train` prompt in [`Jarvis_API.py`](Jarvis_API.py). The model settings (temperature, max reply length, safety filters) are in the same file.

## How it works

1. `Home.py` reads the logins from `.env` and shows the login form.
2. After you sign in, it starts a Gemini chat with the personality prompt from `Jarvis_API.py` as the first two messages, so every reply stays in character.
3. Each message you send goes to Gemini (or to the alarm clock if it mentions "alarm" or "remind"). The reply is shown in the chat and, with sound on, turned into speech by gTTS, saved as `audio.mp3` and played in the page.
4. Messages are also logged per user in memory by `Data.py` for the session.

## Known issues

Jarvis is in alpha, so a few things don't work yet:

- **The Gemini model needs updating.** The code uses `gemini-1.0-pro` through the `google-generativeai` package. Google has retired that model and replaced the package with [`google-genai`](https://ai.google.dev/gemini-api/docs/migrate), so chat replies will fail until the code is moved to a current model.
- **Alarms freeze the app.** The alarm checks the clock in a loop until the time comes, so Jarvis can't answer anything else meanwhile. Times are read as 24-hour digits from your message.
- **The Customize page isn't used yet.** What you type is saved to `user_data.txt`, but Jarvis doesn't read it back.
- **No memory between sessions.** Chat history is kept only while the app runs.
- **Voice:** gTTS only has a female voice. A male, more JARVIS-like voice needs another text-to-speech engine. Suggestions welcome in the issues.
- Passwords in `.env` are plain text, so keep the file private and don't reuse real passwords.

## Project layout

```
Home.py              main page: login, chat, voice, alarms
Jarvis_API.py        Gemini setup and the personality prompt
alarm.py             alarm clock (reads the time from your message)
Data.py              per-user chat log (in memory)
pages/Customize.py   "tell Jarvis about yourself" page
ironman_logo.jpg     page icon
.env.example         template for your API key and logins
requirements.txt     Python packages (Python 3.11)
docs/                screenshot for this README
```

## Contributing

Ideas, bug reports and better voice options are welcome. Open an [issue](https://github.com/Sonic-Joshh/Jarvis/issues) or a pull request. CI checks that the code compiles and has no obvious errors (`ruff check --select F,E9`).

## Credits

- Inspired by JARVIS from Marvel's Iron Man films. This is a fan project, not affiliated with Marvel or Disney.
- AI replies by [Google Gemini](https://ai.google.dev/).
- Speech by [gTTS](https://github.com/pndurette/gTTS) (MIT).
- Web app built with [Streamlit](https://streamlit.io/) and [streamlit-authenticator](https://github.com/mkhorasani/Streamlit-Authenticator).

## License

[MIT](LICENSE)
