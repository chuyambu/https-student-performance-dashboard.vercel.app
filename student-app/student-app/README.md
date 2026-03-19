# Scholar Dash — Student Performance Dashboard

A public-facing student performance dashboard. Upload any Excel file to see live analytics.

## Files
- `index.html` — the full dashboard app
- `data.json` — student data (auto-loaded on open)
- `vercel.json` — Vercel deployment config

## Deploy to Vercel (3 steps)

### Step 1 — Create a free Vercel account
Go to https://vercel.com and sign up for free.

### Step 2 — Install Vercel CLI (optional but fastest)
```bash
npm install -g vercel
```

### Step 3A — Deploy via CLI
```bash
cd student-app
vercel
```
Follow the prompts. Your app will be live at a URL like:
`https://scholar-dash.vercel.app`

### Step 3B — Deploy via Vercel website (no CLI needed)
1. Go to https://vercel.com/new
2. Click "Deploy from your computer" or drag this folder
3. Click Deploy — done!

## Update student data
Edit `data.json` with your real student records. Each entry needs:
```json
{
  "id": "S001",
  "name": "Student Name",
  "grade": 10,
  "scores": { "Math": 88, "Science": 92, "English": 85, "History": 90 },
  "avg": 88.8,
  "status": "Good"
}
```
Status options: "Excellent" (90+), "Good" (75-89), "Average" (60-74), "At Risk" (below 60)

## Upload your own Excel
Users can also upload any .xlsx file directly in the app.
The dashboard auto-detects Name, Grade, and subject score columns.
