# Lesson 3 - Inspect the session and test the quiz

Now that your session has done real work, there is something to inspect. Confirm what the agent is pointed at, then let it drive the quiz in the integrated browser and report what actually happened rather than what it intended.

In this lesson, you will:

- review the project and session controls in the title menu.
- check the plan, session usage, tokens, and context in the usage menu.
- build the .NET project.
- run a browser-level smoke test and fix any failures.

## Review the project details

Select **Build a space quiz** in the title bar to open the project and session menu.

![Illustration of the Build a space quiz title menu. It identifies the space-quiz folder session and provides controls for the path, remote control, name, nested sessions, session ID, sharing, archiving, and deletion.](images/first-steps-app-project-details.svg)

This menu identifies the project that the session is working in and provides controls for managing the session.

1. Confirm that the folder session is for the `space-quiz` project.
2. Select **Path** to confirm that the session is working in the folder you expect.
3. Notice the controls for remote control, renaming, nested sessions, sharing, archiving, and deletion.

## Review the usage details

Select the usage control to the left of the microphone to open the plan and session usage menu. The microphone is between the usage control and **Send**.

![Illustration of the usage menu with the microphone between the usage control and the Send button. It shows the GitHub Copilot Pro+ plan, session AI credits, input and output token counts, and context usage at 16 percent of 400 thousand tokens.](images/first-steps-app-usage-details.svg)

This menu separates account and session usage from the project controls:

- **Plan** shows plan-level usage when that information is available.
- **Session** shows the AI credits used by the current session.
- **Tokens** shows input, cached, output, and reasoning token counts.
- **Context** shows how much of the context window the session has used.

Check **Context** as the session grows. As it fills, the agent has less room for your task, and that is your cue to start a fresh session.

> [!TIP]
> **Most bad results are context problems**
>
> A wrong folder or a nearly full context window explains far more surprises than a bad prompt does.

## Test before Git writes anything

The integrated browser is a real browser, so the agent can drive the quiz and verify its behavior. A successful build alone does not prove that the quiz works. Send the following prompt:

```plaintext
Run dotnet build for SpaceQuiz.csproj, then run a browser-level smoke test for
the quiz in the integrated browser. If the development server is not running,
start it with dotnet run --launch-profile http from this project folder and use
the actual localhost URL it prints. Check keyboard navigation, progress, score
updates, correct and incorrect feedback, and the results screen after all 10
questions. Confirm that one question cannot award points more than once. Fix
any failures, then rebuild and repeat the affected checks. Report what actually
passed; if browser testing is unavailable, say so and provide the checks I must
do manually.
```

1. Watch the integrated browser as the agent runs through the questions.
2. If anything fails, let the agent fix it and rerun the test until everything passes.
3. Move on only when the build and test are green.

If the agent cannot drive the browser, perform those same checks yourself before continuing. Keep the development server running for browser exercises; stop and restart it from the correct project folder if you switch sessions later.

Nothing has been written to Git yet. In the next lesson, you will run `/init create simple rules for the project`, which reads the project as it stands, so it is worth making sure the project works first.

## Summary and next steps

You confirmed the session's project and usage details, then verified the quiz with a browser-level smoke test. Continue to [Lesson 4: Capture project instructions][next-lesson].

[next-lesson]: 04-project-instructions.md

[Previous: Build and polish](02-build-and-polish.md) | [Overview](../README.md) | [Next: Capture project instructions][next-lesson]
