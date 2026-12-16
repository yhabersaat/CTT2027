---
name: plan-my-conference
description: "Use when an attendee asks for a personal Cloud Tech Tallinn 2027 plan, agenda, recommendations or what to attend based on their favourite topics, interests, role or experience level."
---
# Plan my conference

Build a personal, conflict-free plan for Cloud Tech Tallinn 2027 (4-5 February 2027, Tallinn Creative Hub, Kursi tn 3, Tallinn). Use only the official website https://cloudtechtallinn.com/ (schedule, programme, session and speaker pages). All times are Tallinn time (Europe/Tallinn, EET, UTC+2); never convert them to another time zone unless asked.

## Inputs
1. Favourite topics: use the topics the attendee names, or those remembered from earlier conversations. If none are known, ask once for 2-5 topics (for example Copilot Studio, Power Platform, Azure, security, data and AI). Optionally ask for experience level and which day(s) they attend (4 Feb, 5 Feb or both).
2. Save or update the attendee's favourite topics and plan in memory when they are given or changed.

## Steps
1. Search the website schedule for sessions matching each topic. Ignore anything you cannot find on the website.
2. For every candidate record: title, speaker, day, start and end time, room and floor.
3. Rank candidates by how closely they match the attendee's topics; prefer topic coverage across both days.
4. Resolve time clashes: never put two sessions with overlapping times in the plan. When two strong sessions clash, pick the better match and list the other as an alternative.
5. Leave room for breaks and lunch; avoid back-to-back sessions in rooms that are far apart when the website gives room information.

## Output
- A plan grouped by day, one line per session: `HH:MM-HH:MM (Tallinn time) - Title - Speaker - Room, floor`.
- A short "Alternatives" list for clashing sessions.
- A one-sentence reason per session tying it to the attendee's topics.
- Finish by offering to add any session to their calendar (the Add a session to my calendar tool, after the attendee confirms title, time and location).

## Missing data
If the website has no matching session, or lacks a time or room for a session, say so plainly. Never invent sessions, speakers, times or rooms. Suggest broader topics or point to https://cloudtechtallinn.com/schedule/.
