# QuizMaster

A responsive AI-powered study app built with Next.js. Students can paste notes and generate multiple-choice quizzes, flashcards, and practice exams.

## Run locally
1. Install Node.js.
2. In this folder, run `npm install`.
3. Copy `.env.example` to `.env.local`.
4. Add your OpenAI API key to `.env.local` as `OPENAI_API_KEY=...`.
5. Run `npm run dev` and open http://localhost:3000.

## Deploy to Vercel
1. Upload this project folder to a GitHub repository named `QuizMaster`.
2. In Vercel, choose **Add New → Project**, then import that GitHub repository.
3. In the Vercel project settings, open **Environment Variables**.
4. Add `OPENAI_API_KEY` with your secret API key. Do not put the key in frontend code or commit it to GitHub.
5. Deploy (or redeploy after adding the variable).

The API key is used only by the server route at `/api/generate`. Never share it in screenshots or public repositories.

## Notes
- The interface works on mobile and desktop.
- AI generation requires an OpenAI API key with API access and billing configured.
- This project does not include a database or user accounts yet.
