# Working in this project

Apply the relevant [engineering standards](https://github.com/chrisjobando/engineering-standards/blob/main/README.md). Use `~/repos/engineering-standards/README.md` when available; otherwise read the linked source. These are defaults for new projects, not a migration request. The project's requirements, instructions, accepted decisions and checked-in configuration take precedence.

- Keep replies concise and lead with the outcome or decision needed. Keep investigation thorough and include material risks and uncertainty.
- During long-running work, give a brief update roughly every five minutes: what changed, what comes next and any blocker. Make needed user input explicit; surface decisions promptly.
- Start with the requested outcome and acceptance criteria. Read the relevant project docs, decisions, package scripts, neighboring code and tests. Use a matching project skill when available. State consequential assumptions; don't invent product requirements.
- If the project has a product brief, read it first and flag work outside its scope rather than adding it quietly.
- Use the project's glossary terms when one exists. Build features in thin end-to-end slices rather than one layer at a time.
- Keep changes focused and follow the project's stack and organization. Use the standards' web or native Apple guidance as applicable. Validate input, authorize protected operations on the server and avoid shared request state.
- Reuse existing dependencies first. Explain any addition and its cost. Don't provision services, deploy or publish as a side effect of implementation. Keep credentials and personal data out of code, output, prompts and test fixtures.
- For UI work, follow the standards' design, accessibility and interaction guidance. Reuse shared components and tokens; preserve semantic controls, accessible names, distinct keyboard focus and non-color state cues.
- For component adoption, check affected call sites against the installed API and exercise the interaction in the consuming app. A version bump alone doesn't prove adoption.
- For UX comparisons, distinguish observable task improvement from visual preference. Preserve input, selection, scroll and focus across interruptions; guard against duplicate submissions and stale responses.
- Use optimistic UI only for safely reversible changes. Wait for server confirmation on consequential or contested actions. If the outcome is unknown, check the original result rather than repeating the operation.
- Follow the standards' verification procedure and definition of done for the affected work. Exercise behavior changes and a failure case in the relevant runtime; check affected UI at the specified sizes and appearances. Don't weaken checks to get a pass.
- Check project scripts first. Run focused checks, then the project's full verification command for code changes. For documentation-only changes, check links, examples and existing documentation tests. Distinguish local results from platform-only checks; confirm required CI checks passed for the exact revision being merged or released.
- Update relevant docs and summarize checks run, skipped checks and remaining risks. Include UI evidence when applicable; record costly architectural trade-offs in a short decision record.
- State the blast radius of a change before review. Ask before force pushes, recursive deletes, database resets, deploys or other hard-to-undo commands.
- When feedback recurs, propose a type, lint rule or test rather than another instruction. Record reusable investigation findings in project docs. End unfinished work with a handoff: goal, state, next step and verification command.
