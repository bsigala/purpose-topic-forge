# Jung Purpose Topic Forge

A guided, 15-minute exercise that helps first-semester college students find an informative speech topic they actually care about. Students answer questions about early fascinations, what energizes them, their values and who they feel responsible to. The Forge then adds two follow-up questions based on their answers and produces:

- purpose statements,
- three topic seeds,
- three research questions,
- outline starters (definition, process, comparison), and
- a speakable oral citation template.

Inspired by Jung's ideas on individuation and vocation, written in plain language. Built by Benjamin Sigala Jr. for Communication Studies at Rio Hondo College.

## Files

| File | What it is |
| :--- | :--- |
| `index.html` | The Topic Forge app |
| `jung_topic_forge_instructions.html` | Purpose, expected takeaways and step-by-step directions. Students open it from the Instructions button, which unlocks Begin. |

## Features

- **Autosave and resume.** Answers save in the student's browser after every question. If they leave and come back, Begin picks up where they stopped.
- **Editable results.** Students can click any purpose statement, topic seed or research question and reword it before exporting.
- **Export** a plain-text summary to submit or keep.
- **Private.** No accounts, analytics or server. Everything stays on the student's device.

## Accessibility

- Every answer field and chip group is named by its question and described by its hint.
- Chips report whether they are selected; focus moves to the new question each step.
- Progress is exposed to screen readers ("Question 4 of 11"), and save messages are announced.
- Visible keyboard focus outlines.

## Use it in your own class

1. Fork the repo and turn on GitHub Pages (Settings, Pages, deploy from `main`).
2. Edit the questions in the `coreQuestions` array and the follow-ups in `adaptivePrompts` inside `index.html`.
3. Share your Pages link with students, or embed it in your LMS.

## License

MIT. See `LICENSE`.
