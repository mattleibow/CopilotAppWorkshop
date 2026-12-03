# Lesson 11 - Explore a Canvas

A **Canvas** is a shared, bidirectional surface where you and an agent can update the same plan, board, checklist, or dashboard. Explore a Kanban Canvas that turns repository issues into a visual workflow.

In this lesson, you will:

- install a Canvas extension.
- connect the Canvas to the Space Quiz repository.
- move an issue into the Plan column.
- review the planning activity in the Canvas session.

## Install the Repository Issues Kanban Canvas

1. Browse the [Canvas extensions gallery][canvas-gallery].
2. Open the [Repository Issues Kanban extension][kanban-extension].
3. Select **Open in Copilot app** and approve the installation.
4. In the app, open **Customize**, then **Canvas**.
5. Confirm that the extension is installed.

## Start work from the Canvas

1. Select **New session** for the Canvas.
2. Choose the `space-quiz` project.
3. Explore the issue board.
4. Move an issue card from Backlog into **Plan**.
5. Review the planning activity in the Canvas session and the card's status.
6. Review the resulting plan before starting implementation.

![Illustration of the Repository Issues Kanban Canvas with Backlog, Plan, Ready, and Implement lanes. Issue 13, Review screen, is being dragged from Backlog into the Plan lane, while issue 12, Per-question timer, remains in Backlog.](images/first-steps-app-canvas-kanban.svg)

Moving a card into **Plan** asks the Canvas session to start planning that issue with a background agent. The agent can update the card and move it to **Ready** when the plan is complete. Moving a card does not automatically create a new project session.

> [!NOTE]
> The current Repository Issues Kanban extension moves cards with pointer-based drag and drop. If you cannot use that interaction, note the issue number on the board, open the issue from **Issues**, then select **New session** and ask the agent to plan it. This alternative does not move the card.

The Canvas provides a visual way to select and begin work while keeping the agent grounded in the issue.

## Summary and next steps

You used a shared visual surface to start planning an issue. Continue to [Lesson 12: Deploy the site with GitHub Pages][next-lesson].

[canvas-gallery]: https://awesome-copilot.github.com/extensions/
[kanban-extension]: https://awesome-copilot.github.com/extension/accessibility-kanban/
[next-lesson]: 12-deploy-pages.md

[Previous: Continue a session remotely](10-remote.md) | [Overview](../README.md) | [Next: Deploy with GitHub Pages][next-lesson]
