# 🎙️ Hindi–Tamil Meeting Assistant

> Speak or paste a meeting in Hindi or Tamil and get back the **summary, decisions, and action items**, without anyone having to write minutes.

**🔗 Live demo:** https://<your-username>.github.io/<repo-name>/

## Why I built this

Most meeting tools are built for English. But a lot of real meetings in India happen in Hindi, Tamil, or a mix, and those are the meetings where notes get lost and "who was supposed to do what?" turns into an argument two days later.

I wanted to see how far a lightweight, no-install tool could get at pulling out what actually matters: what was decided, and who has to do what. It started as an NLP coursework mini-project and I kept building on it because the problem is genuinely interesting.

## What it does

- 🗣️ **Speech input:** speak in Hindi or Tamil, transcribed live in the browser
- ⌨️ **Text input:** or paste an existing transcript
- ✅ **Action items:** finds tasks someone needs to do
- 📌 **Decisions:** separates "we decided X" from general chat
- 📝 **Summary:** a short recap you can paste into an email

## How it works

1. **Capture:** the browser's Web Speech API turns speech into text in the selected language (`hi-IN` / `ta-IN`). *(confirm)*
2. **Clean up:** the transcript is split into sentences and tidied.
3. **Understand:** each sentence is checked for signals of a task or decision, like Hindi *"करना है"* / *"तय हुआ"* and Tamil *"செய்ய வேண்டும்"*. *(confirm: keyword/rule-based?)*
4. **Sort:** sentences go into Action items, Decisions, or General discussion.
5. **Summarise:** the most important sentences are combined into a short recap.

Everything runs in your browser, so nothing leaves your device. *(delete this line if you call any external API)*

## Try it

**Online:** open the demo link in Chrome or Edge and allow mic access.

**Locally:**
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
# open index.html in your browser
```
No build step, no dependencies.

## Tech

HTML, CSS, vanilla JavaScript · Web Speech API · rule-based NLP for Hindi and Tamil *(confirm)*

## Honest limitations

- Speech accuracy depends on browser, mic, and noise. Tamil can be hit or miss.
- Code-mixed speech (Hinglish / Tanglish) is rougher.
- Rule-based extraction can miss unusual phrasing, so it's a first pass, not a replacement for reading the notes.
- Speech input doesn't work in every browser (e.g. Firefox).

## What I'd do next

- Replace rule-based extraction with a multilingual model (MuRIL / IndicBERT)
- Better code-mixed handling
- Speaker labels to assign action items automatically
- Export to PDF / WhatsApp / email
- More Indian languages

## About me

Built by **Anshula**, final-year Computer Engineering student (Cybersecurity) at SIESGST, Mumbai. Feedback is welcome. Open an issue or reach me on [LinkedIn](https://linkedin.com/in/<your-handle>).
