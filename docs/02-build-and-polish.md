# Lesson 2 - Build and polish the quiz

Use one detailed prompt to scaffold a working Blazor WebAssembly project with the .NET CLI, adapt it into the Space Quiz, and make a visual refinement with the element picker.

In this lesson, you will:

- start from the default .NET 11 Blazor WebAssembly template.
- replace the sample content with a quiz in Razor and C#.
- test the quiz in the integrated browser.
- inspect the generated code.
- refine a selected element while preserving accessibility.

## Build the quiz

Send the following prompt in your `space-quiz` session:

```plaintext
In this empty folder, use the .NET CLI to create the default .NET 11 standalone
Blazor WebAssembly project:
dotnet new blazorwasm --framework net11.0 --name SpaceQuiz --output .

Use the standard template, not --empty or the server-hosted Blazor template. Do
not hand-create the project, package references, or Blazor bootstrapping. First
run dotnet build, start the untouched template with
dotnet run --launch-profile http, and open its actual localhost URL in the
integrated browser to confirm it works. If scaffolding, restore, build, or
startup fails, fix that before editing the app.

Then adapt the generated app into a space exploration quiz with 10 questions, a
progress bar, score counter, and colorful animated feedback (green for correct,
red shake for wrong). Show a results screen with emoji reaction at the end.
Center in a narrow column. Polished, sans-serif, 14-16px body,
prefers-color-scheme. Keep keyboard navigation and visible focus states, and
respect prefers-reduced-motion.

Implement quiz state and behavior in Razor/C#. Keep the generated project and
hosting conventions. Replace the home page and remove the Counter/Weather
samples, sample weather data, and unused navigation. Add or adjust components
and CSS as needed; the template's Bootstrap is fine, but do not add UI
frameworks, JavaScript quiz logic, a backend, authentication, or a database.

Run dotnet build again and verify the quiz in the integrated browser. Keep the
local development server running for the following exercises and report its URL.
```

The agent should run the CLI command before writing application code. This gives it a valid framework-generated project to modify instead of inventing one. Review the initial template build and browser check as well as the finished quiz.

When the agent finishes, play several questions and confirm:

- the progress bar advances.
- the score updates.
- correct answers show a green state.
- incorrect answers use a red shake animation.
- the results screen appears after the final question.

> [!NOTE]
> Blazor needs a running web server; do not open `wwwroot/index.html` as a file. From the project folder, `dotnet run --launch-profile http` starts the SDK's development server without requiring an HTTPS certificate. Open the URL printed in the terminal, since the template chooses a local port.

## Inspect the generated code

Collapse the left sidebar and the right-side browser panel, then review the generated files in the expanded code area:

- `SpaceQuiz.csproj` targets `net11.0` and uses the Blazor WebAssembly SDK.
- `Program.cs` sets up the WebAssembly host and root component.
- `Pages/Home.razor` contains the quiz's UI and C# behavior, possibly using small components or C# types the agent added.
- `wwwroot/css/app.css` and any `.razor.css` files style the app.
- `wwwroot/index.html` is the host document that loads Blazor, not a place to implement the quiz in JavaScript.

Notice the separation between Razor components, C# state, and CSS. Restore both panels when you finish.

## Polish with the element picker

1. Select the element picker in the browser toolbar.
2. Select the quiz heading or answer area.
3. Send the following prompt:

   ```plaintext
   Make the selected element feel more like a mission-control display. Keep it accessible and preserve the existing light and dark themes.
   ```

4. Watch the integrated browser refresh and verify the change.

If the page does not update, refresh it after the build completes. If the server stopped, restart it with `dotnet run --launch-profile http` from the project folder.

## Optional refinements

If you want to continue experimenting, ask the agent to:

- add a subtle star-field background that respects `prefers-reduced-motion`.
- make the results screen more celebratory when the score is 8 or higher.
- improve keyboard focus states, then verify the quiz without a mouse.

## Summary and next steps

You scaffolded a standard Blazor WebAssembly project, then built, inspected, and refined the Space Quiz. Continue to [Lesson 3: Inspect the session and test the quiz][next-lesson].

[next-lesson]: 03-inspect-and-test.md

[Previous: Create the workspace](01-create-workspace.md) | [Overview](../README.md) | [Next: Inspect and test][next-lesson]
