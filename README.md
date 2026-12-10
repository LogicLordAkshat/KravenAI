# KravenAI
 
**An AI-assisted password security toolkit.** Check how strong a password really is, see how it would hold up against common attacks, analyze hashes, generate stronger replacements, and keep an eye on your overall password health, from a web app or a Chrome extension.
 
[Live demo](https://kravnai.netlify.app) · [Architecture](arch.md) · [Supabase setup](SUPABASE_SETUP.md)
 
---
 
## Features
 
- **Password analysis**: entropy, pattern detection (dictionary words, keyboard walks, repeats, etc.), estimated crack times for different hashing speeds, and concrete suggestions for improvement
- **ML-based strength scoring**: an ensemble of Gradient Boosting, Random Forest and Neural Network (MLP) regressors built with scikit-learn, combined with the rule-based analyzer
- **Attack simulator**: an interactive visualization of dictionary, hybrid and brute-force attacks against the password you enter
- **Vulnerability analysis**: generates MD5, SHA-1, SHA-256 and SHA3-256 digests in the browser and shows how each algorithm fares, including quantum-computing considerations
- **Hash analyzer**: ML-assisted vulnerability assessment of a hash and its algorithm (authenticated endpoint)
- **Password generator**: creates stronger, memorable passwords from context you provide, or by hardening an existing one
- **Breach check**: looks up passwords against [Have I Been Pwned](https://haveibeenpwned.com/API/v3#PwnedPasswords) using its k-anonymity range API, so the full password is never sent
- **Password health dashboard**: charts of your password portfolio (Chart.js)
- **Accounts**: sign-up and login through Supabase Auth, with protected routes and an admin dashboard
- **Chrome extension**: password generator, saved entries and profiles, auto-fill, and breach checking from the browser toolbar
- **AI chatbot** assistant for security questions
 
## Tech Stack
 
| Layer | Technology |
| --- | --- |
| Frontend | React 18, React Router, Chart.js / react-chartjs-2, CryptoJS, zxcvbn, hibp, CRACO |
| Backend | Python, Flask, Flask-CORS, Gunicorn |
| ML | scikit-learn, pandas, NumPy, joblib |
| Auth and database | Supabase (Auth + PostgreSQL) |
| Deployment | Netlify (frontend, functions) and Vercel (`vercel.json`, serverless Flask) |
| Extension | Chrome Manifest V3 |
 
## Project Structure
 
```
KravenAI/
├── frontend/                    # React app (Create React App + CRACO)
│   └── src/                     # Pages, components, Supabase client, auth context
├── backend/
│   ├── app.py                   # Flask API
│   ├── password_analyzer.py     # Rule-based analyzer (entropy, patterns, crack times)
│   ├── password_ml/             # ML models, training and feature code
│   ├── hash_ml/                 # Hash vulnerability analyzer
│   ├── password_generator.py
│   ├── supabase_config.py       # Token verification
│   └── train_password_model.py
├── api/                         # Vercel serverless entry point
├── netlify/functions/           # Netlify function
├── password-manager-extension/  # Chrome extension
├── arch.md                      # Architecture diagrams
├── SUPABASE_SETUP.md            # Auth setup guide
└── run.py                       # Starts frontend and backend together
```
 
## Getting Started
 
### Prerequisites
 
- Node.js 16+ and npm
- Python 3.8+
- A free [Supabase](https://supabase.com) project (for authentication)
 
### 1. Clone
 
```bash
git clone https://github.com/LogicLordAkshat/KravenAI.git
cd KravenAI
```
 
### 2. Configure environment variables
 
**Frontend**: create `frontend/.env.local`:
 
```env
REACT_APP_SUPABASE_URL=https://your-project-id.supabase.co
REACT_APP_SUPABASE_ANON_KEY=your_supabase_anon_key
REACT_APP_API_URL=http://localhost:5000/api
```
 
**Backend**: create `backend/.env`:
 
```env
SUPABASE_URL=https://your-project-id.supabase.co
SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_KEY=your_supabase_service_role_key
```
 
> The service role key bypasses Supabase row-level security. Keep it on the server only and never commit it.
 
See [SUPABASE_SETUP.md](SUPABASE_SETUP.md) for how to create the project and set the redirect URLs.
 
### 3. Run the backend
 
```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py                   # http://localhost:5000
```
 
### 4. Run the frontend
 
```bash
cd frontend
npm install
npm start                       # http://localhost:3000
```
 
The dev server proxies `/api` requests to the Flask backend on port 5000.
 
Alternatively, `python run.py` from the project root starts both.
 
### 5. (Optional) Retrain the ML model
 
```bash
cd backend
python train_password_model.py
```
 
## API
 
| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/api/health` | No | Health check |
| `POST` | `/api/analyze-password` | No | Analyze a password: score, entropy, patterns, crack times, suggestions |
| `POST` | `/api/analyze-hash` | Yes (Supabase JWT) | Assess the vulnerability of a hash and algorithm |
| `POST` | `/api/generate-password` | No | Generate a stronger password from a `context` (and optional `existing_password`) |
 
Example:
 
```javascript
const res = await fetch('/api/analyze-password', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ password: 'correct-horse-battery-staple' })
});
const result = await res.json();
```
 
## Chrome Extension
 
1. Open `chrome://extensions` and enable **Developer mode**.
2. Click **Load unpacked** and select the `password-manager-extension/` folder.
3. Pin the KravenAI icon to use the generator, saved entries, and breach check.
 
## Deployment
 
- **Frontend**: Netlify or Vercel. Set the `REACT_APP_*` variables in the host's dashboard.
- **Backend**: `vercel.json` routes `/api/*` to `api/index.py` as a serverless Flask app. Set the backend variables from the section above in Vercel.
 
## Security Notes
 
Passwords are sensitive, so a few honest caveats:
 
- Run the analyzer over HTTPS only. Passwords are sent to the backend for analysis, so use throwaway or modified passwords if you are testing a deployment you do not control.
- The Chrome extension currently stores entries in `chrome.storage.sync`, which is not an encrypted vault. Treat it as a prototype and do not use it for high-value credentials until encryption is added.
- Crack-time figures are estimates based on assumed guess rates, not guarantees.
 
## Roadmap
 
- Encrypt extension storage with a master password
- Rate limiting on public API endpoints
- Automated tests for the analyzer and API
- Pin and document ML model metrics from `train_password_model.py`
 
## Contributing
 
1. Fork the repo
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit and push your changes
4. Open a pull request
 
## License
 
Add a `LICENSE` file (for example, MIT) to make the terms explicit.
 
---
 
Made by [LogicLordAkshat](https://github.com/LogicLordAkshat)
 
