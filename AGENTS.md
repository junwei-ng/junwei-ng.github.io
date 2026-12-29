# Engineering policy

## CI efficiency

Treat CI cost and execution time as engineering requirements. This public
repository currently has no Actions workflows. Standard GitHub-hosted runners in
public repositories and GitHub Pages are free of private-repository compute
charges; larger or otherwise paid runners need an explicit budget decision.

Run relevant checks locally before review. If a workflow is introduced, keep it
small and tied to changed inputs, avoid duplicate branch-push and PR checks,
cancel obsolete PR runs, cache locked dependencies and set explicit job timeouts.
Keep draft work off hosted runners until ready for review. New scheduled work or
platform matrices need a concrete correctness requirement and a cost estimate.

Preserve the site's build and publication contracts. Never report unexecuted
checks as successful or remove necessary validation to improve a timing metric.
Keep private account details, other private repositories, credentials and private
data out of public policy, logs, caches and artifacts.

## Publishing

Follow README.md for paths, metadata and preview commands. Preserve the author's
wording unless editing was requested. Never push private drafts or preview
fixtures to this public repository. Keep published URLs stable and verify the
archive, feed and sitemap after content changes. Open a PR for review and leave
merging to the author unless explicitly instructed otherwise.
