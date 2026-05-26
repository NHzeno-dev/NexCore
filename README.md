# Study Planner & AI Learning Hub

A modern Next.js template for a minimalist study dashboard with:

- Sidebar navigation
- Drag-and-drop study calendar
- Progress bars for each subject
- Pomodoro timer
- Markdown note-taking
- AI Hub with Gemini, Claude, ChatGPT and a quick Back tab
- Dark mode support

## Run locally

1. Install Node.js (recommended: v18+)
2. Install dependencies
   ```bash
   npm install
   ```
3. Start the dev server
   ```bash
   npm run dev
   ```
4. Open http://localhost:3000

## API integration

Add your API keys to a `.env.local` file:

```env
GEMINI_API_KEY=your_key
CLAUDE_API_KEY=your_key
OPENAI_API_KEY=your_key
```

If a key is missing, the demo falls back to a local response so the interface remains usable.
