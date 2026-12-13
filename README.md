# ask-the-truck
## How it works
1. My page sends the question asked to the proxy-key on Render (POST /chat).
2. The proxy-key hides my actual key and replaces it with a secret key and asks Gemini.
3. The proxy-key sends back only the answer. My page shows the answer.

## Where the key is
The key lives in a Render environment variable (GEMINI_API_KEY).
It is NOT in this repo, NOT in my page, and NOT in the browser.
I checked: searching this repo for "AIza" finds nothing.

## Links
- Live site: https://tristyn-ctrl.github.io/ask-the-truck/
- proxy-key: https://proxy-key-89hr.onrender.com/