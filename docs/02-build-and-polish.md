# Lesson 2 - Build and polish the quiz

Use one prompt to scaffold a Blazor WebAssembly project from the default template, adapt it into the Space Quiz, and make a visual refinement with the element picker.

In this lesson, you will:

- start from the default .NET 11 Blazor WebAssembly template.
- replace the sample content with a quiz in Razor and C#.
- test the quiz in the integrated browser.
- inspect the generated code.
- refine a selected element while preserving accessibility.

## Build the quiz

Send the following prompt in your `space-quiz` session:

```plaintext
Create a .NET 11 Blazor WebAssembly app called SpaceQuiz in this folder.
Start from the default blazorwasm template and remove the sample pages.

Make it a space exploration quiz with:
- 10 questions
- a progress bar and score counter
- colorful animated feedback (green for correct, red shake for wrong)
- a results screen with an emoji reaction at the end

Center it in a narrow column.
Polished, sans-serif, 14-16px body, prefers-color-scheme.

Run it and open it in the integrated browser.
```

Starting from the template gives the agent a known-good project to modify instead of inventing one from scratch.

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
- `App.razor` and `Layout/MainLayout.razor` provide routing and the page shell. The agent may have removed the template's navigation menu, Bootstrap, and sample data.
- `Pages/Home.razor` contains the quiz's UI and C# behavior, possibly using small components or C# types the agent added.
- `wwwroot/css/app.css` and any `.razor.css` files style the app.
- `wwwroot/index.html` is the host document that loads Blazor, not a place to implement the quiz in JavaScript.

Notice the separation between Razor components, C# state, and CSS. Restore both panels when you finish.

## Polish with the element picker

1. Select the element picker in the browser toolbar.
2. Select the quiz heading or answer area.
3. Send the following prompt:

   ```plaintext
   Make the selected element feel more like a mission-control display.
   Keep it accessible and preserve the existing light and dark themes.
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
