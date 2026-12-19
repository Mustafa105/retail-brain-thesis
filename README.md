# Retail Brain: AI that helps store managers decide, instead of deciding for them

This is my Master's thesis project (Management of Innovation and Entrepreneurship, Digital Innovation track,
Università degli Studi di Milano, 2026):

*From AI Replacement to Human Augmentation. Behavioral Retail Brain: a multi-agent explainable AI
framework for human/AI collaboration in retail management.*

The code is private while the thesis and the study are running. This page explains the idea,
what the prototype does and how I'm testing it.

## The problem

A lot of the talk about AI in retail is about replacing people. Store managers make many small
decisions every day: how much stock to order, when to run a promotion, how to react when a
competitor cuts prices, how many people to put on shift. I wanted to see what happens if AI
suggests these decisions and explains them, but the manager always makes the final call.

## The prototype

Retail Brain is a web app (Python, Streamlit) that simulates a grocery store through 2026, day by
day, using dummy data for several product categories.

- **9 "agents"** each watch one area: demand forecast, stock risk, replenishment, competitor prices,
  promotions, fresh-product waste, staffing, compliance and profit.
- When something needs a decision, the app raises an alert with a suggestion, the expected effect
  on demand and profit, and **why** (which factors drive the forecast).
- The manager can **approve, reject or change** the suggestion. Every decision is logged.
- The demand forecast is checked against simple baselines (for example "same as last week") before
  it's trusted.
- There's also an optional chat assistant to ask questions about the store's numbers.

## The study

I'm preparing a study to test the prototype with people who work in retail: store managers, assistant managers,
department heads, planners and buyers. Each session takes about 30 minutes:

1. a short questionnaire about how you decide today and how you feel about AI at work
2. about 10 minutes using the app and deciding on a few alerts
3. a short questionnaire and (optionally) a short conversation

Answers are anonymous and only used for the thesis. I will announce on
[LinkedIn](https://www.linkedin.com/in/mustafa-el-fawal/) when the sessions open.

**Research questions:** do managers find it useful and easy compared with how they decide today?
How much do they trust the suggestions, and do they notice when a suggestion is wrong? How much
should the AI decide by itself? Does worry about AI and jobs affect how much they trust it?

## My role

I defined the retail problem, the decisions the app supports, the research questions and the
study (questionnaire, interview and analysis plan), and I'll run the sessions. I built the app
with Claude Code (AI-assisted coding): I described what each part should do, tested it and
decided what to change. Doing it this way let me build a working prototype much bigger than I could
have coded alone in the time of a thesis.

**Tools:** Python, Streamlit, pandas, XGBoost, SHAP (for the explanations), SQLite, Claude Code.

---

© 2026 Mustafa Elfawal, Università degli Studi di Milano. The app and code are not public.
