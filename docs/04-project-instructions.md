# Lesson 4 - Capture project instructions

Now that the quiz is built, polished, and tested, capture how future sessions should treat this project. Agent instructions are read by every session before it starts work, so they save you from repeating the same guidance in every prompt.

In this lesson, you will:

- generate agent instructions with `/init`.
- review the generated file before accepting it.
- trim and personalize the instructions.

## Capture the rules with `/init`

Include a prompt after `/init`. Submitting the command on its own can produce `Command input required`.

1. Run `/init create simple rules for the project` in the app session.
2. Review the generated agent instructions file (usually `.github/copilot-instructions.md`) before accepting it.
3. Trim it to guidance that reflects the actual Blazor project: .NET 11, Razor/C# behavior, accessible, built, and browser-tested.

Keep the useful project-specific facts:

- This is a standalone Blazor WebAssembly app targeting `net11.0`, scaffolded with the default .NET CLI template. Preserve its framework-generated project and hosting conventions.
- Keep quiz logic in Razor/C# and styling in CSS. Avoid adding UI frameworks or extra packages, a backend, authentication, or a database. If the agent removed the template's Bootstrap, record that so later sessions don't bring it back.
- Keep keyboard access, visible focus, light/dark themes, and reduced-motion support.
- Use `dotnet build` and `dotnet run --launch-profile http` from the project folder, then verify changed behavior in the browser.
- Keep the app suitable for static hosting under a GitHub Pages repository path, using relative asset URLs.

Remove generic advice that adds no value. Record the files and commands the agent actually used rather than assuming a more complicated architecture or adding a test framework just for the instructions.

> [!IMPORTANT]
> **Why after polishing?**
>
> `/init` reads the project as it exists right now. Running it after the quiz is built and tested produces instructions that describe real code instead of an empty folder.

## Make it yours

The instructions file is not only for facts about the project. Add the specifics you would otherwise repeat in every prompt, such as how you like code written, naming conventions, which libraries to avoid, and how much commenting you want. Every future session reads this file before it reads your prompt.

## Summary and next steps

Your project now has agent instructions grounded in real code. Continue to [Lesson 5: Publish the project][next-lesson].

[next-lesson]: 05-publish.md

[Previous: Inspect and test](03-inspect-and-test.md) | [Overview](../README.md) | [Next: Publish the project][next-lesson]
