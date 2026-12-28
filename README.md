# Nova GPT Voice — Fixed build

## Why the previous version failed
The screenshot shows the app opened from an Android `content://` local-file address. Its `/api/chat` request therefore had no server to receive it, causing “Failed to fetch”.

## Required setup
This app needs a hosted HTTPS server. The browser HTML is only the interface; the server keeps the OpenAI API key secret and calls the model.

1. Deploy this folder to a Node.js host with HTTPS.
2. Set `OPENAI_API_KEY` in the host's secret/environment settings.
3. Optionally set `OPENAI_MODEL` to a model your API project has access to. Default is `gpt-5.6`.
4. Open the hosted site in Chrome on Android. The server URL is the same website address; enter it in the setup field if it is not auto-detected.
5. Install from Chrome menu → Install app / Add to Home screen. Allow microphone access.

Do not put an API key in the HTML or send it to anyone. API access and billing are separate from a ChatGPT subscription.
