# EduPath AI

A Next.js app that helps junior high school students in Ghana choose a senior high school programme
and explore careers.

## What it does

- **Assessments:** interest, personality and skills quizzes.
- **Careers:** pages on career paths and what each one requires.
- **Chat:** questions about subjects, careers and exam stress, answered by Google Gemini with a
  prompt written for Ghana's school system.

## Run it

You need Node.js 20.9+ and a [Google AI Studio API key](https://aistudio.google.com/apikey).

```bash
cd edupath-ai
npm install
echo "GOOGLE_AI_API_KEY=your-key" > .env.local
npm run dev                 # http://localhost:3000
```

`GOOGLE_AI_MODEL` sets the Gemini model. The default is `gemini-pro`.
