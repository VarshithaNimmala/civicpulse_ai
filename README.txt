CIVICPULSE AI - LOCAL SETUP (WINDOWS / POWERSHELL)

1. Install Python 3.11 or newer from https://www.python.org/downloads/
   During installation, tick "Add Python to PATH".
2. Open this folder in VS Code.
3. Open Terminal > New Terminal (PowerShell).
4. Create and activate a virtual environment:
      py -m venv venv
      .\venv\Scripts\Activate.ps1
   If PowerShell blocks activation, run:
      Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
   Then activate again.
5. Install packages:
      python -m pip install --upgrade pip
      pip install -r requirements.txt
6. Create a file named .env by copying .env.example.
   Put your real Gemini API key after GEMINI_API_KEY=.
   Get a key from https://aistudio.google.com/api-keys
   Never share the key or commit .env to GitHub.
7. Start the app:
      python app.py
8. Open http://127.0.0.1:5000

DEMO FLOW
- Submit one complaint; note the CP-xxxxx tracking ID.
- You can also upload a JPG, PNG or WEBP photo (maximum 8 MB). Gemini vision suggests the civic issue category, severity and summary. Text is optional when a photo is supplied.
- Photo analysis is an AI suggestion, not a verified inspection. Photos are processed in memory and are not saved by this demo.
- Submit a differently worded complaint at the exact same location and category.
- Check the homepage: report count should increase for a detected duplicate.
- Open /admin, change status to In Progress or Resolved.
- Open /track?code=CP-xxxxx to see notifications.

NOTES
- Gemini API is called on every submission. If the key/quota/network fails, the form shows an error instead of pretending AI worked.
- Photo analysis uses Gemini vision. Supported formats: JPEG, PNG and WEBP; maximum upload: 8 MB. Uploaded photos are not persisted by this demo.
- Duplicate matching is a prototype: it requires the same category and exact location text (case-insensitive), then TF-IDF cosine similarity >= 0.32.
- Phone call, walk-in and social media sources are demo labels only; they do not connect to those channels.
- The admin page is open for hackathon demonstration only. Add authentication before any real deployment.
- This is a local prototype; notifications are in-app, not SMS/WhatsApp/email.
