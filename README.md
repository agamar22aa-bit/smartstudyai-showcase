# SmartStudyAI

A study planner for students with several exams close together. You add your exams, course files and free hours, and it builds one shared schedule for the whole exam period.

**[Open the live demo](https://appypy-gaynijbvoguyjhr7ldnvhm.streamlit.app)** (sample data, no sign-up; if it is asleep, click "Yes, get this app back up!" and wait about a minute)

![Study plan screen](screenshots/2_study_plan.png)

*The app is in Hebrew. The screenshots show a demo account.*

## The problem

During exams, students have to decide every day what to study, for which course and for how long. Most plans ignore the hours that are really free, and few say early enough that the time will not suffice.

## How it works

1. **Add exams and files.** The app reads PDF, Word and PowerPoint files and finds the course topics.
2. **Answer a short questionnaire.** How familiar is each topic, and how many hours are free each day?
3. **Get one plan for all exams.** Each day has specific tasks: new material, practice or review.
4. **Take quizzes.** Questions come from the course files, and the results change when each topic is reviewed next.

| Home screen | Courses and exams |
|---|---|
| ![Home screen](screenshots/1_home.png) | ![Courses and exams](screenshots/3_courses.png) |

## Product decisions

- **Free hours are a hard limit.** The plan never schedules more than the student has.
- **It says when time is short.** The app shows how many hours are missing in each course instead of quietly cutting material.
- **Finishing a task is not the same as knowing it.** Only quizzes change the estimate of what the student remembers.
- **It works without AI.** AI services improve topic detection and questions, and there is a local fallback when no key is set.

## The planning method

Reviews are timed with a forgetting-curve model inspired by FSRS: a review is due when expected recall falls below 90%. The planner works backwards from every exam date and weighs topics by importance, size and exam priority.

We compared it with our first version on four simulated exam periods, using an expected-readiness score from 0 to 1:

| Scenario | First version | Current version |
|---|---|---|
| Enough time | 0.99 | 1.00 |
| Five exams close together | 0.51 | 0.69 |
| Uneven free days | 0.58 | 0.86 |
| One hard, distant exam | 0.61 | 0.84 |

These are model results, not measured grades.

## Built with

Python, Streamlit, and SQLite or PostgreSQL. AI services are optional.

## Credits

Built by a team of four Industrial Engineering & Management students and still in development. I led the product definition and was the main contributor to development.

The live demo runs without AI, so the learning space and glossary are not included and quiz questions are simpler than in the full app. The source code is private.
