# VitalFerry plan links

A schedule for measuring blood pressure, temperature or oxygen, written as one link. A person or an AI assistant writes it, and the free
[VitalFerry](https://vitalferry.app) app for iPhone, iPad and Android opens it as a plan. Readings from the person's own Bluetooth device
then fill the plan in.

```
https://vitalferry.app/plan#v=1&name=Morning+and+evening&length=7&kind=blood_pressure&on=every&times=07:00-10:00,19:00-22:00&readings=1
```

This link is blood pressure every morning and evening, one reading each time, for a week. The full description, with what happens when a
link is opened, is at **[vitalferry.app/plan](https://vitalferry.app/plan)**.

## Fields, in this order

| field | value | if left out |
|---|---|---|
| `v` | `1`, always first | needed |
| `name` | a short name, up to 60 characters; spaces as `+`; signs other than letters and digits percent-encoded, such as `%26` for `&` or `%27` for `'` | the app's own name |
| `length` | days the plan runs, `1` to `365` | no end |
| `kind` | `blood_pressure`, `temperature` or `oxygen`; the fields below belong to it; each kind once | needed |
| `on` | `every`; weekdays such as `mon,wed,fri`; `every2` or `every3` for every second or third day | every day |
| `times` | one to four windows a day, `HH:MM-HH:MM`, 24-hour clock, in order, separated by commas; no overlap, not past midnight | needed |
| `readings` | readings each time, `1` to `3` | 1 |
| `wait` | minutes between those readings: `2`, `3`, `5` or `10` | the app's own choice |

For more than one kind, repeat `kind`, `on`, `times`, `readings` and `wait` for each.

- **A schedule and nothing more:** no start date, limits, target values, medicines or advice.
- **A wrong value refuses the whole link;** a field that isn't in the table is left out, and the app says which.
- **Nothing starts by itself:** the app shows the plan, and the person can change it before starting it.
- **The plan stands after the `#`,** which a browser doesn't send to a website. Put no readings or personal details in a link: whoever has
  the link can read it.
- **One plan with one kind of reading,** every day or on chosen weekdays, up to twice a day with one reading each time, is free. VitalFerry Pro, a one-time purchase, adds more.
- **Links need VitalFerry 2.4 or later.**

## Links that last

A valid `v=1` link keeps opening in later versions of the app, with the same schedule. New fields and kinds may be added to version 1;
`v=2` comes only if a field here has to change its meaning.

[`examples.json`](examples.json) has links with the plan each one opens, and links that are refused. The app is tested with the same file.

## For AI agents

[`skills/vitalferry-plan/SKILL.md`](skills/vitalferry-plan/SKILL.md) teaches an agent to write these links, in the
[Agent Skills](https://agentskills.io) format. To install it, copy the folder `skills/vitalferry-plan` to where your agent keeps its skills.
Without skills, copy the request at [vitalferry.app/plan-with-ai](https://vitalferry.app/plan-with-ai) into any assistant.

## About

VitalFerry is made by OG Innovations in the Netherlands. It is not a medical device: it shows what a device sent, unchanged, and says
nothing about what a reading means. Ask your doctor how often to measure and what a reading means. Questions: vitalferry@ogin.dev, or open
an issue here, without health readings in it.

The format, examples and skill are under the [MIT licence](LICENSE), so anyone may write or read these links. The app itself is not open source.
