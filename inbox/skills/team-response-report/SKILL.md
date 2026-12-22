---
name: team-response-report
description: "Report how fast the team answers WhatsApp customers in Wabot: first response time, share answered within 15 minutes, per team member, and waits inside and outside working hours. Use when the user asks about response times, team performance, missed chats, busiest hours or who is slow to reply."
---

# Report on WhatsApp response times

Both tools are for account admins. If the answer says the login is not allowed, tell the user an admin has to ask.

## Which tool

- `get_team_performance`: messages sent, conversations handled, average first response time and the share answered within 15 minutes, for the team and each member, plus follow-ups and open chats.
- `get_team_waiting_report`: when customers write and how long they wait, split into inside and outside working hours, with a per-day series and a weekday-by-hour heatmap of when chats start (Monday is row 0).

Both take `from` and `to` as `YYYY-MM-DD` in the account's time zone. The default is the last 7 days. The waiting report covers up to 93 days. `member_id` narrows `get_team_performance` to one person.

## Reading the numbers

- Each response time comes as `clock` (all hours) and `working` (only minutes inside working hours). A customer who writes at 22:00 and is answered at 09:05 the next morning waited 5 working minutes. Lead with the working figure when it exists; it is the fair one.
- `working` values are empty until an admin sets working hours in the Wabot app, on the **Team members** page under **Working hours**. If they are empty, say so and say where to set them. Do not present clock times as if they were working times.
- `missed_waits_in_hours` counts chats assigned to a member that started inside their hours and waited more than 15 working minutes.
- Outside hours, the waiting report shows how many customers got an AI agent or workflow reply first, and how long the rest waited from opening time.

## How to present it

1. One sentence with the headline: average first response and the share answered within 15 minutes, against the previous period if the user asked for a comparison (call the tool twice).
2. A small table per team member: conversations, average first response, answered within 15 minutes, missed waits.
3. Two or three plain observations from the data: the busiest hours, customers still waiting, how much arrives outside hours.
4. Only suggest changes the numbers support, such as covering a busy hour or letting an AI agent answer outside hours.

Describe what the numbers show. Do not rank people or judge individuals beyond the figures the report gives.
