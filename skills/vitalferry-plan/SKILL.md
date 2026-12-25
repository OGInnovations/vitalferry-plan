---
name: vitalferry-plan
description: Writes a schedule for measuring blood pressure, body temperature or blood oxygen at home as a link that the VitalFerry app (iPhone, iPad, Android) opens as a plan. Use when someone asks for a VitalFerry plan, or wants a home measuring schedule they describe on their phone, filled in by the readings of their own Bluetooth device. Not for choosing a schedule, explaining readings, or reminders to take medicine.
license: MIT
metadata:
  homepage: https://vitalferry.app/plan
  source: https://github.com/OGInnovations/vitalferry-plan
---

# Write a VitalFerry plan link

Write down the schedule the person describes. Never choose one for them: if they haven't said what to measure or at what times, ask first.

## The link

```
https://vitalferry.app/plan#v=1&name=My+week&length=7&kind=blood_pressure&on=every&times=07:00-10:00,19:00-22:00&readings=2&wait=2
```

Fields, in this order:

- `v=1`: always first.
- `name`: a short name in the person's language, at most 60 characters. Write spaces as `+` and percent-encode signs other than letters and digits, such as `%27` for `'`: a bare quote, bracket or `&` cuts the link off.
- `length`: how many days it runs, 1 to 365; two weeks is 14. Always write it when they say how long, for all kinds together. Leave it out only if it has no end.
- `kind`: `blood_pressure`, `temperature` or `oxygen`. No other kinds are possible.
- `on`: `every` (every day), or weekdays such as `mon,wed,fri`, or `every2` or `every3` (every 2nd or 3rd day). Use `every` if they name no days, and don't ask about it.
- `times`: 1 to 4 time windows a day as `HH:MM-HH:MM`, 24-hour clock, in order, separated by commas. They can't overlap or pass midnight. For one time, such as 8:00, make a window of one hour that starts then.
- `readings`: readings each time, 1 to 3. Use 1 if they don't say, and don't ask about it.
- `wait`: minutes between those readings, only 2, 3, 5 or 10. Leave it out if they don't mention it, and don't ask about it.

For more than one kind, repeat `kind`, `on`, `times`, `readings` and `wait` for each. Each kind can appear once.

## What stays out

The link holds only a schedule. Don't add start dates, limits, target values, medicines, readings, personal details or other fields. If part of
what they ask for doesn't fit, still write the link for the rest, and say in one sentence what you left out. One wrong value makes the app
refuse the whole link.

VitalFerry reminds people to measure and nothing else: it has no reminders to take medicine or that depend on a reading's value. Don't suggest
adding those in the app.

## The answer

1. The link, on a line of its own.
2. The same link again in a code block, to copy when a tap doesn't open it.
3. One sentence: the link shows the plan, VitalFerry 2.4 or later opens it, and they can change everything before they start it.

If they ask about cost: one plan with one kind, every day or on chosen weekdays, up to twice a day with one reading each time, is free; more needs VitalFerry Pro, a one-time purchase.

How often to measure and what a reading means are questions for their doctor. All rules and more examples: https://vitalferry.app/plan
