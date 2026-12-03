# Lesson 7 - Plan before you edit

Not every issue should start with edits. Plan mode researches the project, proposes an approach, and waits for your approval before any code changes.

In this lesson, you will:

- start a session for a second issue in Plan mode.
- review and refine the agent's proposed plan.
- approve the plan and choose how the session continues.

## Agree on the approach before any code changes

1. Open a **second issue** from **Issues**, select **New session**, and use a new worktree from the default branch.
2. In the session configuration, choose **Plan** instead of **Interactive** or **Autopilot**.
3. Send the following prompt and let the agent investigate without changing files:

   ```plaintext
   Plan how to implement this issue in the existing .NET 11 standalone Blazor
   WebAssembly quiz. Investigate the project, list the Razor/C#/CSS files you
   would change, and call out risks to quiz state, accessibility, and static
   GitHub Pages hosting. Preserve the existing CLI-generated project conventions
   and avoid adding a backend or UI framework. Include dotnet build and browser
   verification of the acceptance criteria. Stop before making any edits.
   ```

4. Read the proposed plan and request changes if something is missing.
5. Approve the plan.
6. When prompted, choose whether the session continues in **Interactive** or **Autopilot** mode.

Let the session implement the approved plan, build the app, and verify the acceptance criteria in its own worktree's browser session, using an unused port as described in Lesson 6. This second issue is independent of the first, which has not been merged, so its worktree will not contain the first issue's changes.

In the next lesson, return to the **first issue's session from Lesson 6** to create its pull request. You can apply the same review loop to this second session afterward.

> [!TIP]
> **When Plan mode pays off**
>
> Use Plan mode for anything ambiguous, cross-cutting, or expensive to undo. The cheapest place to fix a bad approach is before the first edit.

## Summary and next steps

You agreed on an approach with the agent before it wrote any code. Continue to [Lesson 8: Complete the Copilot review loop][next-lesson].

[next-lesson]: 08-review-loop.md

[Previous: Work with issues and sessions](06-issues-and-sessions.md) | [Overview](../README.md) | [Next: Complete the review loop][next-lesson]
