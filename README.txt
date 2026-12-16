FlowGPT app package
===================

This is a small installable Progressive Web App (PWA). It includes the FlowGPT
website, app manifest, service worker, and app icons.

Run locally
-----------
For a quick preview, open index.html in a modern browser. Chat works as a
website; offline installation requires HTTPS or localhost.

Install
-------
Host the files at the root of an HTTPS website. Use the browser's Install app
or Add to Home Screen action. The service worker caches the app shell; AI
responses still need an internet connection.

Included files
--------------
index.html                 Main FlowGPT app
manifest.webmanifest       App name, display mode, theme, and icons
service-worker.js          Offline app-shell cache
assets/flowgpt-mark.svg    FlowGPT vector brand mark
icons/icon-192.png         Standard app icon
icons/icon-512.png         Large and maskable app icon

Important
---------
The sign-in screen is a local demo only. There is no account server, no
password authentication, and no payment processing. Do not enter a real
password. Chat history and settings are stored in the browser on this device.

AI service limits
-----------------
Anonymous AI access is provided by Pollinations and is currently limited to
one reply every 45 seconds per shared network. FlowGPT sends the provider's
currently listed anonymous model ID; its presets change the instructions, not
the underlying model. With a key, available models are loaded from the
provider's chat-completions catalog. Stale model selections reset to Auto; an
invalid model response retries once with a supported default. The site cannot
remove a network-wide provider limit. FlowGPT adds no local cooldown or
automatic retry after the provider rejects a request.
Adding a personal Pollinations API key uses that key's quota and may incur
charges. Keys are stored in this browser only; never share them.

Image requests
--------------
Image generation is not connected. GPT-6 Luna in the anonymous catalog is a
text-only model, and a ChatGPT subscription cannot be called from this static
site. OpenAI image generation requires its separate API and key. FlowGPT does
not send image requests to Pollinations or load saved Pollinations images.

Roblox Studio Builder generates Luau code and setup instructions only. It does
not connect to Roblox accounts or directly edit/publish Studio projects. Never
provide Roblox passwords, session cookies, or account tokens to the app. Review
and test generated code in Roblox Studio before using it.
