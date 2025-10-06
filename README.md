    # AI Data Analysis (Next.js + Gemini 1.5 Flash)

    This lightweight project lets you upload CSV/XLSX files, ask natural language questions, get numeric answers, view charts, and see the generated SQL query.

## Quick start (local)
1. Unzip the package.
2. `npm install`
3. Create a `.env.local` file with:
```
GEMINI_API_KEY=your_google_ai_studio_key_here
GEMINI_MODEL=gemini-1.5-flash
```
4. `npm run dev`

## Deploy to Vercel
1. Push repo to GitHub.
2. Import project to Vercel.
3. In Vercel Project Settings -> Environment Variables add `GEMINI_API_KEY` and set `GEMINI_MODEL` to `gemini-1.5-flash`.
4. Deploy.

## Notes
- This package is lightweight (no node_modules). Run `npm install` after extraction.
- The API route in `/pages/api/ask.js` calls Google Generative Language API and expects JSON output from the model.
