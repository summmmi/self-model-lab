Self Model Lab — static browser edition

Deploy using GitHub Pages from a public repository:
1. Create a GitHub account and a new PUBLIC repository.
2. Upload index.html to the repository root.
3. Repository Settings -> Pages -> Deploy from a branch -> main / root -> Save.
4. Wait for GitHub Pages URL, then open it on your phone.

Important security:
- This is a static page. The user enters their OpenAI API key into the browser and it is sent directly to api.openai.com.
- The key is not embedded in the repository and is not saved by this page, but browser memory/network requests can expose it to the device/browser environment. Do not use a key with broad privileges or billing limits you cannot afford. Create a dedicated restricted key and revoke it after testing.
- The page is public; anyone can load the app but cannot call the API without their own key.
- API billing is separate from ChatGPT subscription.
- Browser-only direct API calls may be blocked by provider/browser CORS policy or organization settings. If so, a backend is required.
