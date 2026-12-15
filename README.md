# Embedded systems quiz helper

An Angular 20 quiz app for an embedded systems exam: a dashboard, one question at a time, and a result at the end.

## What is in here

- `src/app/dashboard` - the starting screen.
- `src/app/question-card` - the question component.
- `src/app/quiz.service.ts` - the quiz state: current question, score, progress.
- `src/app/data/questions.ts` - the questions and their answers, written in TypeScript.
- `src/app/char-code-pipe.ts` - a small pipe used by the question screen.

## What it does

Runs a fixed set of questions, keeps score in the service, and shows the result at the end. Everything is client-side and the question bank is a TypeScript file.

## What it is not

- No backend and no accounts; progress is lost on reload.
- `App.tsx` and `index.tsx` at the repository root are leftovers from a React start before the Angular build; the app does not use them.

## Running it

`npm install`, then `npm start`.
