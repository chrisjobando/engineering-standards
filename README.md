# Engineering standards

Use these defaults to start a project, not to retrofit an existing one. Keep the parts that solve a real problem. The project's requirements, accepted decisions and checked-in configuration take precedence.

**Adopt selectively.** Merge the [Copilot instructions](.github/copilot-instructions.md) into the project's instructions. Adapt the versions, scripts and paths to match the project. Use the [product brief](brief-template.md) to agree on what to build. Use the [decision record](decision-template.md) for choices that will be expensive to reverse; a PR note is enough for a local convention.

## Find the right standard

- **Start or scope work:** [Product definition](#define-the-product-first), [web stack](#start-with-one-working-path) and [native Apple apps](#native-apple-apps).
- **Choose tools and services:** [Dependencies](#decide-what-to-add) and [hosting](#hosting-and-deployment).
- **Build or review UI:** [Design and accessibility](#design-and-accessibility) and [interaction principles](#interaction-principles).
- **Verify and hand off:** [Verification](#verify-and-review), [definition of done](#definition-of-done) and [AI context and skills](#ai-context-and-skills).

## Define the product first

For a new app or a major feature, work through these stages in order. Skip them for fixes and small changes.

1. **Brief:** Write a one-page [product brief](brief-template.md) covering the problem, core feature, acceptance criteria, success measure and what's out of scope. Have the agent interview you in short rounds and recommend an answer to each question. It looks up the facts; you make the decisions. Label guesses as guesses. Define key domain terms in a short glossary, such as `docs/glossary.md`, so the brief, code and agents use the same words.
2. **Design:** Compare a few directions for the core feature using the same content and real components. Start from Obando UI and the [design defaults](#design-and-accessibility). Record what you chose and rejected so later rounds don't reopen it.
3. **Technical plan:** Before writing code, trace the systems the change touches. When consequential uncertainty remains, compare two approaches and test the riskiest assumption with a small experiment. Otherwise, use the simplest approach that meets the brief. Use a [decision record](decision-template.md) for choices that are costly to reverse.
4. **Build:** Give the agent the brief, design and plan. Finish the core feature before adding others, then add one at a time. Build each in thin slices that work end to end, from UI to data, rather than one layer at a time. Keep going until it meets the [definition of done](#definition-of-done).

Update the brief when evidence changes the plan. Don't let extra scope slip in during implementation.

## Start with one working path

These defaults are for web projects. For iOS, iPadOS or macOS, see [Native Apple apps](#native-apple-apps).

- **Toolchain:** Node 24, pnpm 10.33.1, strict TypeScript, SvelteKit 3, Svelte 5 and Vite 8. Keep the package manager version and lockfile in sync. Review upgrades separately from feature work.
- **Routes:** Put page composition, loading and actions in `src/routes`. Keep feature-specific components and tests near their callers. Move reusable code to `src/lib` once a second use clarifies its API.
- **Server:** Keep privileged clients and private configuration in `src/lib/server`. Validate external input and authorize protected operations on the server. Return only fields the page needs. Keep request-specific state out of shared module variables.
- **UI:** Import `@chrisjobando/obando-ui/style.css` once at the app root and use Svelte exports from `@chrisjobando/obando-ui/svelte`. Prefer native CSS and shared tokens. Use starter utilities or opt into Tailwind 4 if it simplifies recurring styles.

## Decide what to add

First check the platform and existing dependencies. For a new package, explain the gap, compare a no-dependency solution, and check maintenance, license, compatibility, bundle cost and data handling. Keep provider-specific code behind a small boundary that can be tested locally.

| When there is a need for… | Consider |
| --- | --- |
| Shared runtime validation | Zod |
| A missing accessible interaction or icon | Bits UI or Lucide, respectively |
| Isolated component review or browser journeys | Storybook or Playwright, respectively |
| Hosting, backend services or DNS | [Hosting and deployment](#hosting-and-deployment) |
| Error reporting with sensitive fields removed | Sentry |
| Sign-in, password reset or other app emails | Resend. Supabase's [built-in email](https://supabase.com/docs/guides/auth/auth-smtp) only reaches your Supabase team, so connect a provider before launch. |
| Learning whether people use a feature | A database query first. Use PostHog when that can't answer the question, and update the privacy policy before turning it on. |
| Rate limits, caching or a queue shared across server requests | Upstash, after checking the limits built into Supabase and the host |
| Scheduled jobs, or work that needs retries or outlasts a request | Trigger.dev, when the host's own scheduled jobs aren't enough |
| Precise symbol lookup for a coding agent | A [language server in Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/add-lsp-servers) |

These are options, not configured services. Before adopting a service, document ownership, environment variable **names**, local fallback, cost and rollback. Never put credentials or real user data in examples, logs, prompts or fixtures.

## Hosting and deployment

Choose the host based on what must run when a request arrives. An interactive site can still be static if all its UI logic runs in the browser.

| When the project needs… | Consider |
| --- | --- |
| Only prebuilt files, such as a portfolio, documentation or a component guide | GitHub Pages |
| Server-side rendering per request, SvelteKit form actions or API routes that run on the server | Vercel |
| Managed Postgres, authentication or realtime updates | Supabase |
| DNS and custom domain management | Cloudflare |

A static frontend can call Supabase directly with a publishable key and appropriate access policies. Keep privileged operations and secrets on a server, never in the browser build.

Use `<project>.chrisobando.dev` for public projects, for example `ui.chrisobando.dev`. Configure the custom domain on the individual hosting project and point its DNS record to the host. Verify HTTPS and redirects before sharing the URL.

Record the chosen services and why they fit in the project's repository. Use a [decision record](decision-template.md) if switching later would be costly.

## Native Apple apps

Choose SwiftUI when the product needs Apple platform features or App Store distribution. Otherwise, stay on the web.

### Toolchain and data

- **Versions:** Use the current stable Xcode and the Swift 6 language mode. Record the minimum OS version in the project. Check [Apple's upcoming requirements](https://developer.apple.com/news/upcoming-requirements/) before each release.
- **State and storage:** Use Observation for shared state and async/await for asynchronous work. Add SwiftData only when the app needs to store data on the device.
- **Startup performance:** Measure cold-launch time to first usable screen and full content under realistic and constrained network conditions. Keep the first screen off the network critical path where possible: load independent requests concurrently, defer nonessential content, and consider showing a minimal cached snapshot while refreshing it. Treat cached data as potentially stale, never as authorization; avoid exposing protected content and clear or refresh it on sign-out or session expiry.
- **Secrets:** Keep them out of the app bundle, where anyone can extract them. Store user tokens in Keychain.
- **Tests:** Use Swift Testing for logic and XCUITest for key journeys.
- **Agent tools:** `xcrun agent skills export` [exports Xcode's skills](https://developer.apple.com/documentation/xcode/extending-and-customizing-agents), and `xcrun mcpbridge` [connects an external agent to Xcode](https://developer.apple.com/documentation/xcode/giving-external-agents-access-to-xcode). Both need full Xcode selected, not just the Command Line Tools. Use them for correct APIs, not visual style.

### Match Obando UI

A SwiftUI app should look and feel like Obando UI, not stock iOS. Carry over its type, colors, outlines, surfaces, spacing, depth, selection marks and motion. Apply them to navigation, menus, sheets and notices as well as buttons and fields, so default system styling doesn't sit beside Obando-styled controls.

- **Source of truth:** Take values from the stylesheet of a released [Obando UI](https://github.com/chrisjobando/obando-ui) version. Keep them in one theme file with semantic light and dark names, and note the version. Don't scatter copied numbers through views.
- **Controls:** Style real SwiftUI controls with `ButtonStyle`, `ToggleStyle` and similar. Build a custom control only when styling can't reach the design. Preserve VoiceOver, keyboard input, text editing and the back-swipe gesture.
- **Touch:** Show the resting edge and pressed inset on touch. Reserve the hover lift for a pointer on iPad or Mac.
- **Fonts:** Bundle Outfit and IBM Plex Sans as TTF or OTF files with their licenses; Obando UI ships only WOFF2. Use `Font.custom(_:size:relativeTo:)` so text scales with Dynamic Type.
- **System screens:** Leave permission prompts and other system-owned screens as Apple draws them.
- **Sharing:** Keep the theme and styles in the first app. Extract a Swift package once a second app needs them.

Check VoiceOver, large text sizes, both appearances and Reduce Motion.

## Design and accessibility

| Area | Default |
| --- | --- |
| Type and color | Outfit headings; IBM Plex Sans for UI and body. Lavender `#C6ADF7` in light mode, Violet `#BCA3FF` in dark mode. Use dark labels on accent buttons and 4% dither on decorative surfaces, not text. |
| Controls | Crisp neutral 1px outline; solid purple shadow offset 2px right and down on hover; 2px inset while pressed; 1px inset plus a checkmark when selected. Keep a separate visible `:focus-visible` indicator in every state. |
| Spacing | 12px row gaps; 24px content insets and section gaps. |
| Motion | Use subtle 60, 100, 160 or 220ms transitions only in response to user actions. Keep optional parallax on decorative background dots, never on content, focus rings or hit targets. Avoid entrance and resize animations. Remove nonessential motion for `prefers-reduced-motion: reduce`. |

**Example, not a required layout:** For a list and its detail, open detail in a drawer below 600px, stack the panes from 600px to below 880px, and show them side by side from 880px. Preserve selection across resizes. For a modal drawer, move focus inside, contain it, support Escape and return focus to the opener on close.

Use semantic controls, accessible names and programmatically exposed selection. Check keyboard order, contrast in both themes, zoom and reduced motion. Cover loading, empty, error and recovery states where applicable; don't rely on color alone.

### Interaction principles

Choose what fits the task. Before comparing designs, decide what would favor the change over the current experience, such as correcting an error without retyping valid fields. Separate that observation from visual preference.

- **Reveal detail as needed.** Keep the primary action and its consequences visible. Put less common options behind a clearly labeled control.
- **Match feedback to the action.** A checkmark can confirm a local selection. For a slow save, acknowledge the action promptly, show what's pending, then confirm the result or explain how to recover.
- **Keep the user's place.** Preserve relevant input, selection, scroll position and focus through updates, errors and interruptions. Don't let a late response overwrite newer work or steal focus.
- **Distinguish pending from done.** Update optimistically only when you can safely undo the change on failure. For consequential or contested actions, such as booking the last seat, wait for server confirmation before showing success.
- **Avoid duplicate effects.** Treat repeated activation of a pending submission as one operation. If a booking times out, show that the outcome is unknown. Check the original booking's status without booking again.
- **Use motion to explain a change.** Never make the next action wait for an animation. Keep the same cues available with reduced motion. When reviewing motion, use a short recording or intermediate frames to show what happens during the transition, not just its endpoints.

When adopting a shared component, compare the affected screens' imports and props with the installed package's exports and types. Exercise the interaction in the consuming app. A version bump alone doesn't show that a screen uses the component.

## Verify and review

Apply checks to the affected behavior: UI changes need browser or native-app inspection; backend and package changes need their relevant runtime checks; documentation-only changes need link and example checks, plus documentation tests if the project has them.

1. Define the expected result and, for behavior changes, one meaningful failure case. Check the target project's scripts first; the commands here describe the starter, where `pnpm dev` starts local inspection.
2. Test changed logic with small deterministic cases. Test components through labels, roles and user actions. Use synthetic fixtures for service boundaries. For a bug, reproduce it with a failing test before the fix when practical.
3. Run focused checks first, then the project's verification command for code changes before handoff. The starter's `pnpm verify` runs type checks, lint, unit tests, a fresh build and browser journeys.
4. Keep the PR focused. State its blast radius: the callers, data and users the change can affect. Explain the problem, chosen trade-off, verification results and anything skipped. Include visual evidence for UI changes and a rollback path for risky changes. Update affected docs and resolve review feedback before merge.

**UI review findings.** Classify each finding as a reproduced defect, usability improvement, visual preference or unverified risk; include evidence and task impact. Don't present unobserved, source-only risks as reproduced defects or conformance failures.

**UI checks.** For web UI changes, check phone, tablet and desktop widths, such as 390, 768 and 1280px, in both themes and across affected breakpoints. For native UI, check supported device sizes and appearances. Exercise relevant consumer configurations, including meaningful optional-callback variants, and realistic text expansion with long or translated text. Choose focused cases for the affected behavior, not an exhaustive matrix for every component or tiny change. Distinguish actual browser zoom from root font/text scaling or a resized, reflow-equivalent viewport; label what was tested and its coverage limits. Test focus and activation immediately; measure final geometry after motion settles. For motion changes, inspect a controlled intermediate frame and reduced motion. Avoid fixed sleeps and blanket retries.

**Operational reliability.** If a booking succeeds but the confirmation email fails, report both outcomes. Log the operation ID, failed step and cause. Reconcile uncertain outcomes with the source of truth before retrying, and retry only unfinished work that's safe to repeat.

**Release and rollback.** Check that the app, data, configuration, dependencies and build artifacts work together after both rollout and rollback. A tested restore shows you can recover data; an untested backup doesn't. For irreversible changes, identify the point of no return and plan how to fix problems going forward.

For versioned applications, never push release changes directly to `main` or another default or protected branch. Open a pull request, pass the repository's required CI and release checks on the exact candidate revision, and follow its review and merge process. Tag and publish only after the PR is merged; verify production is serving that merge commit. For an urgent release, expedite the PR and checks instead of bypassing them.

### Keep local verification and CI in sync

- Give contributors one project-specific verification command and reuse it in CI. Make platform-only checks explicit and report their evidence separately from local results.
- Group failures by what needs attention. Separate missing reference images, visual differences and behavior failures. Keep evidence from the failing run and review baseline changes rather than weakening checks to get a pass.
- Before merging or releasing, confirm required CI checks passed for the exact revision being merged or released, not a previous green run.

### Definition of done

A change is done when all applicable checks above pass:

- **Acceptance criteria:** The agreed criteria, in the brief when one exists, have been checked with evidence.
- **Real behavior:** Behavior changes have been exercised in the running app or relevant runtime, including the failure case. Passing isolated tests alone isn't enough.
- **Handoff:** Relevant docs are updated, and the summary states checks run, skipped checks and remaining risks.

If a check fails, fix the cause and run it again. Don't weaken the check or change the criteria to get a pass. If the same check keeps failing or can't be run, stop and report what's unfinished.

## AI context and skills

Give an assistant the goal, acceptance criteria, constraints, relevant files and a verification command. Distinguish facts from assumptions. Keep stable conventions in repository instructions and project-specific decisions in `docs/decisions/`.

- **Provide design context.** For UI work, point to the project's current tokens, components, brand assets and approved examples instead of copying their values into prompts. Record consequential design choices and the reasons alternatives were rejected alongside the project; link to those decisions when asking an agent to explore or implement a design. Share only assets and examples the project is allowed to use.
- **Keep communication concise.** Lead with the outcome or the specific action or decision needed from the user, with only enough context to act. Avoid walls of text and repeated summaries without omitting material risks or uncertainty. Keep investigation and verification thorough.
- **Give periodic updates.** During long-running tasks, provide a brief update roughly every five minutes: what changed, what comes next and any blocker. Make clear whether user input is needed, and surface blockers requiring a decision promptly rather than waiting for the next update.
- **Encode recurring feedback.** When the same review comment comes up twice, prefer a type, lint rule or test over another line of instructions.
- **Prune agent instructions.** Periodically remove duplicate guidance and rules that no longer match the project. Link to the source of truth instead of copying it.
- **Prove the workflow before automating it.** Run it manually until it reliably produces the expected result and handles a failure case. Fix recurring failures before automating the steps.
- **Keep findings.** When an investigation answers a question that will come up again, record the answer in the project's docs so later work starts from it.
- **Hand off.** End a long or unfinished session with a short note: goal, current state, next step and the command that verifies it.
- **Confirm destructive commands.** Have the agent ask before force pushes, recursive deletes, database resets, production deploys or anything else that's hard to undo.

For a repeated workflow, consider a focused `.github/skills/<name>/SKILL.md` with a clear trigger, required inputs, steps, stop conditions and a way to verify success. For example, a UI review skill could check keyboard focus, both themes, breakpoint edges and reduced motion, then report results without changing the app. Keep one-off tasks out of shared instructions.

### Optional CodeGraph indexing

Adopt CodeGraph selectively for nontrivial codebases where tracing callers, dependencies or relationships helps exploration. It is not a universal requirement or a CI/build gate; skip it for documentation-only repositories and unrelated edits.

- **Use a fresh index when available.** For exploratory relationship questions, prefer an existing index after checking its source revision, branch/worktree and language/file coverage. Verify findings against source. If the index is missing, stale or unsupported for the question, fall back to precise code search or LSP. Missing edges are not evidence that a relationship does not exist, especially for unindexed files or cross-language boundaries.
- **Keep indexing reusable.** Use the global `codegraph-index` skill maintained in `chrisjobando/copilot-skills` to create or refresh an index when useful. Refresh after meaningful source changes, or branch/worktree changes that leave it stale. Keep tool-specific setup and commands in the skill, not these standards.
- **Keep index state local.** Keep the database and runtime state out of version control. Exclude generated files, private data and dependencies from indexing.

### Continuous skill improvement

Periodically review where skills slow down development or need repeated corrections. [Microsoft SkillOpt](https://github.com/microsoft/SkillOpt) is optional. Run it manually when useful, never on a schedule or as a required development step.

Prefer synthetic scenarios over private session transcripts. Use existing routing and behavioral evaluations to compare proposed changes against the current skill. Get human approval before applying changes.
