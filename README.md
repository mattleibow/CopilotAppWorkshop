# GitHub Copilot app tour with .NET 11 and Blazor WebAssembly

Take a beginner-friendly, hands-on tour of the GitHub Copilot app. You will build a colorful Space Quiz from an empty folder and take it through the complete development loop, from your first prompt to a reviewed pull request and a live GitHub Pages site.

This adaptation keeps the original workshop's flow, prompts, and illustrations, but uses **ASP.NET Core standalone Blazor WebAssembly on .NET 11** instead of a single HTML file. Copilot starts with the default `dotnet new blazorwasm` template, verifies it works, and then adapts it into the quiz. The focus is still learning the Copilot app, not building a complex application.

You need the GitHub Copilot app, a GitHub account with Copilot access, and the [.NET 11 SDK](https://dotnet.microsoft.com/download/dotnet/11.0). The quiz runs C# in the browser and publishes as static files; no backend, database, Node.js, or AOT workload is needed.

> [!NOTE]
> This repository contains the workshop instructions and illustrations, not a starter or completed quiz. Create your own `space-quiz` folder when you reach Lesson 1. No documentation-site setup is required: read these Markdown files directly on GitHub.

## Lessons

The original numbering is preserved: there are 14 lessons, numbered 0 through 13.

- [0. Prerequisites and setup](docs/00-prerequisites.md): Verify prerequisites, install the app and .NET SDK, choose a model, and explore the workspace.
- [1. Create the workspace](docs/01-create-workspace.md): Start an Interactive session in an empty local folder.
- [2. Build and polish](docs/02-build-and-polish.md): Scaffold the default Blazor WebAssembly template, build the quiz, and refine it in the integrated browser.
- [3. Inspect and test](docs/03-inspect-and-test.md): Review session details, build the app, and run a browser-level smoke test.
- [4. Capture project instructions](docs/04-project-instructions.md): Generate and tailor agent instructions with `/init`.
- [5. Publish the project](docs/05-publish.md): Create a public GitHub repository from your local project.
- [6. Work with issues and sessions](docs/06-issues-and-sessions.md): Create a backlog, implement one issue in an isolated worktree, and review the diff.
- [7. Plan before you edit](docs/07-plan-mode.md): Use Plan mode to agree on an approach for a second issue.
- [8. Complete the review loop](docs/08-review-loop.md): Open a pull request, address review feedback, and merge.
- [9. Automate issue triage](docs/09-automations.md): Schedule and run a weekly issue-triage automation.
- [10. Continue a session remotely](docs/10-remote.md) (optional): Follow an in-progress local session with `/remote`.
- [11. Explore a Canvas](docs/11-canvas.md): Start work from a Repository Issues Kanban Canvas.
- [12. Deploy with GitHub Pages](docs/12-deploy-pages.md): Review a .NET publish-and-deploy workflow, merge it, and verify the live site.
- [13. Review and next steps](docs/13-review.md): Recap the workflow and continue learning.

## Get started

[Start with Lesson 0: Prerequisites and setup](docs/00-prerequisites.md).

## Attribution and reuse

Adapted from the [GitHub Copilot app first-steps workshop](https://github-samples.github.io/copilot-workshops/first-steps/copilot-app/) in [github-samples/copilot-workshops](https://github.com/github-samples/copilot-workshops/tree/309ed76f13b85f3a02461125a6b6ceadcbfbf32c/docs/first-steps/copilot-app), based on revision `309ed76f13b85f3a02461125a6b6ceadcbfbf32c`.

The original workshop was created by [James Montemagno](https://github.com/jamesmontemagno) and adapted from [First Steps with GitHub Copilot](https://github.com/jamesmontemagno/first-steps-with-github-copilot). Workshop text and the eight original SVG illustrations are reused under the [MIT License](LICENSE), preserving the [upstream GitHub notice](https://github.com/github-samples/copilot-workshops/blob/309ed76f13b85f3a02461125a6b6ceadcbfbf32c/LICENSE) and [James Montemagno's notice](https://github.com/jamesmontemagno/first-steps-with-github-copilot/blob/main/LICENSE).

The illustrations show the original Copilot app tour. UI labels, filenames, example issues, and usage values may differ from your session. In particular, the original Changes illustration shows an HTML file; your quiz uses Razor, C#, and CSS.