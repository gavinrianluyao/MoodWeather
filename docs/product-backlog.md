# Mood Weather — Product Backlog

Imported from `GROUP7_MOODWEATHER_Product_Backlog_added_3_stories_each.xlsx` (2026-12-02).

## Team and project
- Subject: IT317 - Project Management | Section: G5 | Group: 7
- Project: Mood Weather
- Product Owner: Justin Chrisleigh M. Alqueza
- Business Analyst: Jason L. Masocol
- Scrum Master: Gavin Rian T. Luyao

## Workbook notes
- `Product Backlog` is the source worksheet. `User Story List` is a formula-driven mirror, not a separate set of stories.
- 48 user stories are listed; all Product Owner decisions are `Approved`.
- All six INVEST inputs (I/N/V/E/S/T) are `Y` for each story; the workbook formula therefore evaluates each as `Yes`.
- The source workbook also records detailed acceptance criteria and Product Owner value comments. This Markdown index preserves the approved story statements, feature groupings, priority, sprint, dependencies, and WBS references.

## Approved backlog

### Epic 1: User Authentication
#### 1.1.1 Registration – required-field validation and duplicate-account check (`F1.1.1`)
- **S1.1.1-1** — As a new user, I want to create an account using my name, email address, and password, so that I can keep my mood records private under my own account.
  - Priority: Must; Sprint: Sprint 2; Dependencies: None (first story built); WBS: 1.1.1.1–1.1.1.3
- **S1.1.1-2** — As a new user, I want to be told when my email address is already registered, so that I do not create a duplicate account by mistake.
  - Priority: Must; Sprint: Sprint 2; Dependencies: S1.1.1-1; WBS: 1.1.1.2–1.1.1.4
- **S1.1.1-3** — As a new user, I want to see the password requirements on the registration screen before I submit, so that I can choose an acceptable password the first time.
  - Priority: Should; Sprint: Sprint 2; Dependencies: S1.1.1-1; WBS: 1.1.1.1–1.1.1.4
#### 1.1.2 Login – secure login with sessions so each user accesses only their own records (`F1.1.2`)
- **S1.1.2-1** — As a registered user, I want to log in with my email and password, so that I can open my own mood records.
  - Priority: Must; Sprint: Sprint 2; Dependencies: S1.1.1-1; WBS: 1.1.2.1, 1.1.2.2, 1.1.2.4
- **S1.1.2-2** — As a signed-in user, I want the system to show me only my own records, so that my personal mood data stays private from other users.
  - Priority: Must; Sprint: Sprint 2; Dependencies: S1.1.2-1; WBS: 1.1.2.3, 1.1.2.4
- **S1.1.2-3** — As a registered user, I want my account to be locked for a short time after repeated wrong passwords, so that no one can guess my password by trying again and again.
  - Priority: Should; Sprint: Sprint 2; Dependencies: S1.1.2-1; WBS: 1.1.2.1–1.1.2.4
#### 1.1.3 Profile and Logout – profile fields with validation; logout that ends the session (`F1.1.3`)
- **S1.1.3-1** — As a registered user, I want to view and update my profile information, so that my account details stay correct.
  - Priority: Must; Sprint: Sprint 2; Dependencies: S1.1.2-1; WBS: 1.1.3.1, 1.1.3.2, 1.1.3.4
- **S1.1.3-2** — As a signed-in user, I want to log out of my account, so that no one else can see my records on a shared device.
  - Priority: Must; Sprint: Sprint 2; Dependencies: S1.1.2-1; WBS: 1.1.3.3, 1.1.3.4
- **S1.1.3-3** — As a registered user, I want to change my password by entering my current password and a new one, so that my account stays secure.
  - Priority: Should; Sprint: Sprint 2; Dependencies: S1.1.2-1; WBS: 1.1.3.1–1.1.3.4
### Epic 2: User Entry and Tracking
#### 1.2.1 Daily Mood Entry – mood, stress, energy, and sleep ratings on a predefined scale, saved with the entry date (`F1.2.1`)
- **S1.2.1-1** — As a signed-in user, I want to rate my mood, stress, energy, and sleep quality for today on a 1 to 5 scale, so that I can record how my day went in a few seconds without writing a journal.
  - Priority: Must; Sprint: Sprint 3; Dependencies: S1.1.2-2 (needs a session); WBS: 1.2.1.1–1.2.1.5
- **S1.2.1-2** — As a signed-in user, I want the entry screen to show today's saved ratings when I have already logged today, so that I do not enter the same day twice by mistake.
  - Priority: Should; Sprint: Sprint 3; Dependencies: S1.2.1-1, S1.2.2-2; WBS: 1.2.1.1–1.2.1.5
- **S1.2.1-3** — As a signed-in user, I want each rating option to show a short label (such as Very low or Very high), so that I rate consistently from day to day.
  - Priority: Should; Sprint: Sprint 3; Dependencies: S1.2.1-1; WBS: 1.2.1.1, 1.2.1.2
#### 1.2.2 Input Validation – valid rating range, one entry per day, and clear error messages (`F1.2.2`)
- **S1.2.2-1** — As a signed-in user, I want invalid or missing ratings to be rejected with a clear message, so that my saved records are accurate.
  - Priority: Must; Sprint: Sprint 3; Dependencies: S1.2.1-1; WBS: 1.2.2.1–1.2.2.3
- **S1.2.2-2** — As a signed-in user, I want the system to allow only one entry per day, so that my daily records are not duplicated and my statistics are not distorted.
  - Priority: Must; Sprint: Sprint 3; Dependencies: S1.2.1-1; WBS: 1.2.2.1–1.2.2.3
- **S1.2.2-3** — As a signed-in user, I want a double click on Save to create only one entry and a failed save to show a message, so that my records are not duplicated or lost without my knowing.
  - Priority: Should; Sprint: Sprint 3; Dependencies: S1.2.1-1; WBS: 1.2.2.1–1.2.2.3
#### 1.2.3 Edit and Delete Entries – edit past entries; delete with a confirmation message (`F1.2.3`)
- **S1.2.3-1** — As a signed-in user, I want to edit my past entries, so that I can correct a rating I entered by mistake.
  - Priority: Should; Sprint: Sprint 3; Dependencies: S1.2.1-1; WBS: 1.2.3.1, 1.2.3.3
- **S1.2.3-2** — As a signed-in user, I want to delete an entry after a confirmation message, so that I can remove a wrong entry without deleting it by accident.
  - Priority: Should; Sprint: Sprint 3; Dependencies: S1.2.1-1; WBS: 1.2.3.2, 1.2.3.3
- **S1.2.3-3** — As a signed-in user, I want to cancel an edit without saving, so that my original ratings are kept if I change my mind.
  - Priority: Could; Sprint: Sprint 3; Dependencies: S1.2.3-1; WBS: 1.2.3.1, 1.2.3.3
### Epic 3: Mood Classification and Presentation
#### 1.3.1 Mood Weather Classification – rule-based rating ranges for Sunny, Partly Cloudy, Cloudy, Rainy, and Stormy (`F1.3.1`)
- **S1.3.1-1** — As a signed-in user, I want my four ratings to be converted into a weather category (Sunny, Partly Cloudy, Cloudy, Rainy, or Stormy), so that I can understand my day at a glance.
  - Priority: Must; Sprint: Sprint 3; Dependencies: S1.2.1-1 (sample data can stand in); WBS: 1.3.1.1–1.3.1.4
- **S1.3.1-2** — As a signed-in user, I want each weather category to have a short plain-language meaning, so that I understand what Sunny, Rainy, and the other categories say about my day.
  - Priority: Should; Sprint: Sprint 3; Dependencies: S1.3.1-1; WBS: 1.3.1.1–1.3.1.4
- **S1.3.1-3** — As a signed-in user, I want to see my Mood Score next to the weather category, so that I understand how my category was decided.
  - Priority: Should; Sprint: Sprint 3; Dependencies: S1.3.1-1; WBS: 1.3.1.1–1.3.1.4
#### 1.3.2 Mood Weather Card – card showing the date, ratings, and weather category (`F1.3.2`)
- **S1.3.2-1** — As a signed-in user, I want a Mood Weather Card that shows the date, my four ratings, and the weather category, so that I can see a clear summary of any day.
  - Priority: Must; Sprint: Sprint 4; Dependencies: S1.3.1-1; WBS: 1.3.2.1–1.3.2.4
- **S1.3.2-2** — As a signed-in user, I want each weather category to have its own icon and color, so that I can recognize my day instantly.
  - Priority: Should; Sprint: Sprint 4; Dependencies: S1.3.2-1; WBS: 1.3.2.1–1.3.2.4
- **S1.3.2-3** — As a signed-in user, I want the card to show the weather category in a larger, more prominent display than the ratings, so that I can read my day at a glance.
  - Priority: Could; Sprint: Sprint 4; Dependencies: S1.3.2-1; WBS: 1.3.2.1–1.3.2.4
#### 1.3.3 Dashboard – today's Mood Weather Card and monthly summary (`F1.3.3`)
- **S1.3.3-1** — As a signed-in user, I want a dashboard that shows today's Mood Weather Card, so that I can see how today is going as soon as I log in.
  - Priority: Must; Sprint: Sprint 4; Dependencies: S1.3.2-1; WBS: 1.3.3.1–1.3.3.3
- **S1.3.3-2** — As a signed-in user, I want a monthly summary on my dashboard, so that I can see how my current month is going.
  - Priority: Should; Sprint: Sprint 4; Dependencies: S1.3.1-1; WBS: 1.3.3.2, 1.3.3.3
- **S1.3.3-3** — As a signed-in user, I want quick links on my dashboard to log my mood, view history, and open the forecast, so that I can reach the main features in one click.
  - Priority: Should; Sprint: Sprint 4; Dependencies: S1.3.3-1; WBS: 1.3.3.1–1.3.3.3
#### 1.3.4 Not-a-Diagnosis Disclaimer – shown on the card, dashboard, and forecast screens (`F1.3.4`)
- **S1.3.4-1** — As a user, I want a clear not-a-diagnosis disclaimer on the card, dashboard, and forecast screens, so that I understand the app is for personal reflection and not medical advice.
  - Priority: Must; Sprint: Sprint 4–5; Dependencies: S1.3.2-1, S1.3.3-1, S1.5.3-1 (shown on these screens); WBS: 1.3.4.1–1.3.4.3
- **S1.3.4-2** — As a new user, I want to see the disclaimer when I register and confirm that I understand it, so that I know the app is for reflection and not medical advice before I start.
  - Priority: Should; Sprint: Sprint 4–5; Dependencies: S1.1.1-1, S1.3.4-1; WBS: 1.3.4.1–1.3.4.3
- **S1.3.4-3** — As a user, I want an "About & Disclaimer" link on every screen, so that I can read the notice again at any time.
  - Priority: Should; Sprint: Sprint 4–5; Dependencies: S1.3.4-1; WBS: 1.3.4.1–1.3.4.3
### Epic 4: Mood History and Statistics
#### 1.4.1 Mood History – previous entries retrieved by date, including when no records exist (`F1.4.1`)
- **S1.4.1-1** — As a signed-in user, I want to look up my previous entries by date, so that I can review how I felt on past days.
  - Priority: Must; Sprint: Sprint 4; Dependencies: S1.2.1-1; WBS: 1.4.1.1–1.4.1.3
- **S1.4.1-2** — As a signed-in user, I want to filter my history by a date range, so that I can review a specific week or month.
  - Priority: Must; Sprint: Sprint 4; Dependencies: S1.4.1-1; WBS: 1.4.1.1–1.4.1.3
- **S1.4.1-3** — As a signed-in user with many entries, I want my history to be split into pages of 10 entries, so that the list loads quickly and is easy to read.
  - Priority: Could; Sprint: Sprint 4; Dependencies: S1.4.1-1; WBS: 1.4.1.1–1.4.1.3
#### 1.4.2 Mood Statistics – averages and summary values for mood, stress, energy, and sleep (`F1.4.2`)
- **S1.4.2-1** — As a signed-in user, I want to see averages and summary values for mood, stress, energy, and sleep, so that I can see my overall levels.
  - Priority: Must; Sprint: Sprint 4; Dependencies: S1.2.1-1; WBS: 1.4.2.1–1.4.2.3
- **S1.4.2-2** — As a signed-in user, I want to choose the period for my statistics (this month, last 30 days, or all time), so that I can see how my levels change over time.
  - Priority: Should; Sprint: Sprint 4; Dependencies: S1.4.2-1; WBS: 1.4.2.1–1.4.2.3
- **S1.4.2-3** — As a signed-in user, I want to see my best day and my hardest day, so that I can recall the days that stood out.
  - Priority: Could; Sprint: Sprint 4; Dependencies: S1.4.2-1, S1.3.1-3; WBS: 1.4.2.1–1.4.2.3
#### 1.4.3 Monthly Pattern Analysis – weather category counts and basic comparison of the four factors (`F1.4.3`)
- **S1.4.3-1** — As a signed-in user, I want to see how many days of each weather category I had in a chosen month, so that I can see how my month looked overall.
  - Priority: Should; Sprint: Sprint 5; Dependencies: S1.3.1-1, S1.2.1-1; WBS: 1.4.3.2, 1.4.3.3, 1.4.3.5
- **S1.4.3-2** — As a signed-in user, I want a basic comparison of my mood, stress, energy, and sleep ratings in a chosen month, so that I can notice habits that go with good days and hard days.
  - Priority: Could; Sprint: Sprint 5; Dependencies: S1.4.3-1; WBS: 1.4.3.1, 1.4.3.4
- **S1.4.3-3** — As a signed-in user, I want a monthly calendar that shows the weather icon of each day I logged, so that I can see my pattern across the month at a glance.
  - Priority: Could; Sprint: Sprint 5; Dependencies: S1.4.3-1, S1.3.2-2; WBS: 1.4.3.1–1.4.3.5
### Epic 5: Pattern-Based Forecasting and Reminders
#### 1.5.1 Personal Mood Forecast – rule-based estimate from previous records, with a minimum record count and too-few-records handling (`F1.5.1`)
- **S1.5.1-1** — As a signed-in user, I want an estimate of my upcoming mood weather based on my previous entries, so that I can anticipate my coming days.
  - Priority: Should; Sprint: Sprint 5; Dependencies: S1.2.1-1, S1.3.1-1; WBS: 1.5.1.1, 1.5.1.2, 1.5.1.4
- **S1.5.1-2** — As a signed-in user with few entries, I want to be told how many more entries I need before a forecast is available, so that I know when I can expect a forecast.
  - Priority: Must; Sprint: Sprint 5; Dependencies: S1.5.1-1; WBS: 1.5.1.3, 1.5.1.4
- **S1.5.1-3** — As a signed-in user, I want to see which entries the forecast is based on, so that I understand where the estimate comes from.
  - Priority: Should; Sprint: Sprint 5; Dependencies: S1.5.1-1; WBS: 1.5.1.1–1.5.1.4
#### 1.5.2 Daily Reflection Reminder – in-app reminder at a set time to complete the daily entry (`F1.5.2`)
- **S1.5.2-1** — As a signed-in user, I want an in-app reminder to complete my daily entry, so that I do not forget to log my mood.
  - Priority: Should; Sprint: Sprint 5; Dependencies: S1.2.1-1; WBS: 1.5.2.1–1.5.2.4
- **S1.5.2-2** — As a signed-in user, I want to turn the daily reminder on or off, so that I only see it if I want it.
  - Priority: Should; Sprint: Sprint 5; Dependencies: S1.5.2-1; WBS: 1.5.2.1–1.5.2.4
- **S1.5.2-3** — As a signed-in user, I want to choose the time of my daily reminder, so that it fits my own routine.
  - Priority: Could; Sprint: Sprint 5; Dependencies: S1.5.2-1, S1.5.2-2; WBS: 1.5.2.1–1.5.2.4
#### 1.5.3 Forecast Result Display – estimated upcoming mood weather, labeled as an estimate (`F1.5.3`)
- **S1.5.3-1** — As a signed-in user, I want the forecast shown as an estimated weather category that is clearly labeled as an estimate, so that I do not mistake it for a guaranteed prediction.
  - Priority: Must; Sprint: Sprint 5; Dependencies: S1.5.1-1 (sample data can stand in); WBS: 1.5.3.1–1.5.3.3
- **S1.5.3-2** — As a signed-in user, I want the forecast to show the date it applies to and when it was calculated, so that I know how current the estimate is.
  - Priority: Should; Sprint: Sprint 5; Dependencies: S1.5.1-1; WBS: 1.5.3.1–1.5.3.3
- **S1.5.3-3** — As a signed-in user, I want a small forecast tile on my dashboard, so that I can see my estimate without opening another screen.
  - Priority: Should; Sprint: Sprint 5; Dependencies: S1.3.3-1, S1.5.1-1, S1.5.1-2; WBS: 1.5.3.1–1.5.3.3
