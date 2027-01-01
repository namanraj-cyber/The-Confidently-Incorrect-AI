# The Confidently Incorrect AI

A Chrome extension that explains the meaning and tone of a Discord message in simple English, using a language model running on your own computer.

**Status:** experimental prototype, development paused.

## Why I built it

Busy Discord servers get hundreds of messages a day, and catching up takes a long time. I wanted a private assistant that could help me understand what people were saying.

## What it does now

1. You paste a message into the extension popup.
2. The extension sends it to DeepSeek-R1 1.5B through Ollama on `localhost`.
3. The model's explanation of its meaning and tone appears in the popup.

**Not built yet:** reading chats automatically, summarising conversations and suggesting replies.

## Tech stack

JavaScript, HTML, CSS, Chrome Extension (Manifest V3), Ollama, DeepSeek-R1 1.5B

## Running it

1. Install Ollama, then run `ollama pull deepseek-r1:1.5b`.
2. Open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and select this folder.
3. See [setup-guide.md](setup-guide.md) for the full setup, and [architecture.md](architecture.md) for how the parts connect.

## What I learned

- Building a Chrome extension
- Calling a local model's API from JavaScript
- Debugging CORS errors
- Small models can sound confident and still be wrong

## Limitations

- It can give factually incorrect answers.
- It struggles with anime references and internet slang.
- It has no live web search.

## Next steps

- Summarise several pasted messages at once
- Compare a larger model on the same test messages
