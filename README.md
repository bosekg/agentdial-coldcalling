# AgentDial Cold Calling Script

## How to deploy on Vercel — step by step

### 1. Push to GitHub
- Go to github.com → New repository
- Name it anything e.g. `agentdial-script`
- Set to Private if you want
- Click Create repository
- Upload all files from this folder (drag & drop in GitHub UI)
- Click Commit changes

### 2. Deploy on Vercel
- Go to vercel.com → Log in
- Click **Add New → Project**
- Click **Import** next to your GitHub repo
- On the config screen:
  - **Framework Preset** → select **"Vite"**
  - **Root Directory** → leave empty (just `.`)
  - **Build Command** → `npm run build`
  - **Output Directory** → `dist`
  - **Install Command** → `npm install`
- Click **Deploy**
- Done ✅

## Run locally
```bash
npm install
npm run dev
```
