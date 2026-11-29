# 🧭 CareerCompass AI

An AI-powered career development platform for students.
## Live app
https://shiva25052007.github.io/careercompass-ai/

Use your own Gemini API key, or tap "Try demo mode (no AI)".

## Demo video
https://drive.google.com/file/d/1qseW600c4vQU-xsx_lCeBSe3Rzu3Pmec/view?usp=drivesdk

## Problem
Students often don't know which career suits them, what skills they lack, or what to study next.

## Features
- **Career matches:** AI suggests 3 careers based on course, interests and skills
- **Skill check:** AI creates a quiz, combined with self-ratings
- **Skill-gap analysis:** level = 70% quiz + 30% self-rating, against an 80% target
- **Confidence check:** flags skills rated well above the quiz score
- **Roadmap:** AI writes the tasks; the app fits them into your weekly hours
- **Progress tracking:** tick off tasks (saved in your browser)
- **AI gap insight:** strengths, weaknesses and what to do first
- **Projects and interview prep:** three project levels, interview questions and career tips
- **Dashboard:** week milestones, per-skill task progress and a target-timeline check
- **Retake:** repeat the skill check and compare with previous levels (same questions, shuffled options)
- **Demo mode:** sample data and simple rules, without AI

## Tech stack
HTML, CSS, JavaScript and the Google Gemini API. No backend.

## Setup instructions
No installation or build step. Download the repository and open `index.html` in a modern browser, or host it with GitHub Pages. Enter your own Gemini API key, or choose demo mode.

## AI tools and services used
- **Google Gemini API** (in the app): tries `gemini-3.5-flash-lite`, then `gemini-3.8-flash`, then `gemini-3.1-flash-lite`
- **Claude (Anthropic):** used to write the code and this README
- **GitHub Pages:** optional hosting

## Privacy and security
No API key is stored in this repository, and the app does not save it. Profile details are sent to Google's Gemini API in AI mode. Roadmap data and your profile are saved in your browser until you choose "Start again".

## Limitations
Fit scores, quiz results and study hours are estimates. AI output can be wrong. A production version would keep API calls on a backend.
