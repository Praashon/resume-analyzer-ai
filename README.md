# ResumInsight

Upload your resume, add the job you want, and get AI feedback on how well the two match.

## What you get

- An overall score and an **ATS score** for the role
- Feedback on **tone and style**, **content**, **structure** and **skills**
- A saved history of every resume you have analysed

## How it works

The PDF is converted to an image in the browser with PDF.js. Sign-in, file storage, saved results and the AI model all come from [Puter.js](https://puter.com), so there is no backend to run and no API key to set up.

## Stack

React 19, React Router 7, TypeScript, Zustand, Tailwind CSS, PDF.js, Puter.js

## Run it locally

```bash
git clone https://github.com/Praashon/resume-analyzer-ai.git
cd resume-analyzer-ai
npm install
npm run dev
```

The terminal prints the local address. You sign in with a Puter account the first time.

## Build

```bash
npm run build
npm start
```

A `Dockerfile` is included as well.
