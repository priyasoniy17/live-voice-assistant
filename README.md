````md
# Steps to Run Backend (Voice Agent Setup)

## 1. Create a new project
Run the following command to initialize a new LiveKit voice agent project:

```bash
uv init livekit-gemini-agent --bare
cd livekit-gemini-agent
````

---

## 2. Install dependencies

Install the required packages using following command:

```bash
uv add \
  "livekit-agents[silero,google]~=1.4" \
  "livekit-plugins-ai-coustics" \
  "python-dotenv"
```

---

## 3. Create environment file

Create a `.env` file in the root directory and add the following variables:
Get Gemini API key from Google AI Studio and your LiveKit credentials at cloud.livekit.io.


```env
LIVEKIT_API_KEY=<your API Key>
LIVEKIT_API_SECRET=<your API Secret>
LIVEKIT_URL=wss://voice-based-muxjke5j.livekit.cloud
GOOGLE_API_KEY=<Your Google API Key>
```

---

## 4. Download model files

Run the following command to download required models:

```bash
uv run agent.py download-files
```

---

## 5. Test via console

Run the agent in console mode:

```bash
uv run agent.py console
```

---

## 6. Run development mode (Agent Console)

Start the development server:

```bash
uv run agent.py dev
```

---

## 7. Open LiveKit Agent Console

Go to:

```
https://cloud.livekit.io/projects/p_2wiv8kyc1e9/agents/console?agentName=my-agent
```

Then enter your agent name to view real-time analytics.

```

If you want, I can also:
- :contentReference[oaicite:0]{index=0}
- or :contentReference[oaicite:1]{index=1} 👍
```
