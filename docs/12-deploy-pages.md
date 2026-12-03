# Lesson 12 - Deploy the site with GitHub Pages

Give the Space Quiz a public home by deploying it with GitHub Pages. Copilot can prepare the workflow and guide the deployment, but you remain responsible for reviewing the changes and confirming that the site is live.

In this lesson, you will:

- ask Copilot to configure a GitHub Pages deployment.
- review the workflow and pull request before merging.
- follow the deployment and verify the published site.

## Scenario

The Space Quiz is already in your own GitHub repository, but people still need a simple way to try it. A standalone Blazor WebAssembly app publishes as static files, so GitHub Pages can host it without an ASP.NET Core server. The .NET WebAssembly runtime is downloaded and runs in the visitor's browser.

Unlike the original single-file quiz, this app must be built and published first. Deploy the contents of the published `wwwroot`, not the source folder. The project site will normally live at `https://<your-account>.github.io/space-quiz/`, so the published HTML needs `<base href="/space-quiz/">` with the trailing slash. Keep the local development base path as `/`.

These deployment steps apply to your generated quiz repository, not this workshop's Markdown repository.

For this workshop, publish with `-p:WasmBuildNative=false`. This skips optional native runtime relinking, so publishing does not depend on an Emscripten toolchain even if WebAssembly workloads are already installed. The app still runs on WebAssembly; the trade-off is a larger runtime download than an optimized, relinked publish.

## Ask Copilot to prepare the deployment

> [!WARNING]
> Creating a pull request can commit and push code. Review your approval settings and the destination repository before sending this prompt. With **Approve all**, do not expect a separate confirmation prompt.

Start a new worktree session from the updated default branch of `space-quiz`, after merging the features you want to publish. Send this prompt:

```plaintext
Prepare a GitHub Pages deployment for this .NET 11 standalone Blazor WebAssembly
repository. Create a GitHub Actions workflow that explicitly installs the .NET
11 SDK and runs this publish command:
dotnet publish SpaceQuiz.csproj --configuration Release \
  --output publish -p:WasmBuildNative=false

Upload only publish/wwwroot with the official Pages artifact action before
deploying with the official Pages deployment action. Include the _framework
assets and keep generated publish output ignored by Git.

Configure the published index.html base href for this repository's actual Pages
path, with a trailing slash (normally /space-quiz/). Adjust the published HTML
only; keep the source's local development base href as /. Use relative asset
URLs. Keep the quiz at its single root route; do not introduce a backend, AOT,
custom compression loader, or unnecessary deep-link routing.

Deploy only after changes reach the actual default branch, not from an unmerged
pull request. Use the required Pages permissions and environment, with minimal
permissions elsewhere. Publish artifacts directly through Actions rather than
committing generated assets or running them through Jekyll; preserve the
_framework folder and do not transform hashed framework files.

Add a README describing the app and its dotnet build/run commands if one does
not already exist. Create a pull request with these changes and report its link
and any required Pages settings or permissions. Do not merge, enable
auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## Review the workflow and pull request

1. Confirm that the README is added only if the repository does not already have one.
2. Review the pull request changes, including the workflow's build and deployment steps, triggers, and permissions.
3. Confirm that the workflow deploys from the default branch, not from an unmerged pull request.
4. Request any corrections and review the updated diff. Wait for the required pull request checks to pass before authorizing a merge.

For the Blazor-specific parts, check that:

- `actions/setup-dotnet` selects an `11.0` SDK rather than relying on the runner's preinstalled SDK.
- The Release publish command succeeds and the uploaded directory is `publish/wwwroot`, including `index.html` and `_framework`. Uploading the source `wwwroot` would omit the compiled app.
- The publish command includes `-p:WasmBuildNative=false`; native relinking and AOT tooling are not required for this exercise.
- The published base href matches the actual Pages URL and has a trailing slash. Local development still uses `/`, and CSS/image URLs do not start with `/` and accidentally bypass the repository path.
- The workflow uses the official `actions/configure-pages`, `actions/upload-pages-artifact`, and `actions/deploy-pages` actions, with `contents: read` for checkout and `pages: write` / `id-token: write` where deployment requires them.
- Deployment targets the `github-pages` environment and the intended default branch. Any pull request build must not deploy.

Direct Actions artifact deployment does not need a Jekyll build or a `.nojekyll` workaround. The important check is that `_framework` is present in the artifact. Keep the default uncompressed framework files; custom Brotli handling is outside this workshop.

See the [official Blazor GitHub Pages guidance][blazor-pages] for background on base paths and static deployment.

## Authorize the merge and deployment

> [!WARNING]
> The following prompt authorizes the agent to merge the reviewed pull request, change repository Pages settings, and publish the site. Send it only after completing your review and confirming the repository and pull request. Approval settings may allow these actions without another confirmation prompt.

Replace `<PR_NUMBER>` with the number of the pull request you reviewed, then send this separate prompt:

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its
merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull
request only after required checks pass, and monitor the deployment until it
succeeds. Report the final URL of the live website. If you lack permission to
enable Pages or merge, tell me exactly what I need to approve or do; do not
report success until the site is live.
```

![Three-stage diagram: a merged space-quiz pull request; a successful GitHub Actions Deploy website run with Build website, Upload artifact, and Deploy to Pages steps; and the live Space Quiz at yourname.github.io/space-quiz/.](images/first-steps-app-pages-deploy.svg)

## Verify the deployment

1. Follow the GitHub Actions deployment run until it succeeds.
2. Open the reported URL and confirm that the Space Quiz loads.
3. In the browser's developer tools, check that framework, CSS, and image requests succeed under the repository path. A blank page or a loading screen that never finishes is not a successful deployment.
4. Answer questions, verify the score and results screen, and refresh the root quiz URL. If resources return 404, inspect the published base href, relative asset URLs, and the uploaded `_framework` folder before retrying.

If the agent cannot enable Pages or merge the pull request, follow the specific instructions it provides. Do not treat the task as complete until the deployment succeeds and the live site loads.

## Summary and next steps

Your Space Quiz is now available as a live site, and you have verified the deployment instead of relying on the agent's report. Continue to [Lesson 13: Review and next steps][next-lesson].

[next-lesson]: 13-review.md
[blazor-pages]: https://learn.microsoft.com/aspnet/core/blazor/host-and-deploy/webassembly/github-pages?view=aspnetcore-11.0

[Previous: Explore a Canvas](11-canvas.md) | [Overview](../README.md) | [Next: Review and next steps][next-lesson]
