# Lesson 5 - Publish the project

Publish the Space Quiz so you can manage issues, use isolated worktrees, and complete a pull request workflow.

In this lesson, you will:

- initialize the folder as a Git repository.
- create and push a public GitHub repository.
- link the project to GitHub in the Copilot app.

## Publish the repository

> [!WARNING]
> Depending on your approval settings, the agent may ask for confirmation before it creates a repository or pushes code, or those actions may be approved automatically. With **Approve all**, do not expect a separate confirmation prompt. Review your settings, the requested action, and the destination before sending the publishing prompt.

Send the following prompt:

```plaintext
Initialize this folder as a Git repository. If there is no .gitignore, create the standard .NET one with dotnet new gitignore. Ensure bin, obj, and any local publish output are ignored and not staged; include the project, Razor/C#/CSS source, static source assets, and project instructions. Create an initial commit and create a new public GitHub repository named space-quiz in my account. Push the current branch and set it as the default branch. Refresh the project within this app so the GitHub project is linked.
```

After the agent finishes:

1. Open the new repository on GitHub.
2. Confirm that `SpaceQuiz.csproj`, `Program.cs`, your Razor/CSS source, and `wwwroot/index.html` are present.
3. Confirm that `bin`, `obj`, and generated publish output were not committed.
4. Return to the Copilot app and confirm that the project is linked to the repository.

This publishes your quiz's source repository, not a live website. You will configure GitHub Pages for this generated app in Lesson 12; this workshop's documentation repository is separate.

## Summary and next steps

Your project is now a GitHub repository. Continue to [Lesson 6: Work with issues and sessions][next-lesson].

[next-lesson]: 06-issues-and-sessions.md

[Previous: Capture project instructions](04-project-instructions.md) | [Overview](../README.md) | [Next: Work with issues and sessions][next-lesson]
