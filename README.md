# RugSnare · MCP pull request example

[See the bot's comment](https://github.com/Paraphern/rugsnare-review-example/pull/1#issuecomment-7733512798) · [Latest JSON report](https://rugsnare-results.rugsnare.workers.dev/v1/Paraphern/rugsnare-review-example/1) · [Install RugSnare](https://github.com/apps/rugsnare/installations/new)

This maintainer-operated example uses synthetic data. Changing the required argument of `greet` from `name` to `username` rejects one saved call. Restoring `name` clears the finding. The app reads snapshots and does not execute PR code.

## Test in your own public repository

1. Use a public non-fork test repository. Choose **Only select repositories** during installation.
2. Copy [review.json](.rugsnare/review.json) to the same path on the default branch. Remove `publishReviewComment` and `commentPilot`. Keep `reviewPullRequests` and `publishReviewSummary` true only if you want hourly checks and a public summary.
3. After installation, open a non-draft PR from the same repo. Rename `name` in properties and required only. Leave the saved call unchanged.
4. After the hourly run, check `https://rugsnare-results.rugsnare.workers.dev/v1/OWNER/REPOSITORY/PR_NUMBER` using your details. Verify both commit IDs. Expect one broken example. Restore the original field with a formatting-only diff. Expect zero after refresh. A missing report is inconclusive.

[Setup, limits and data handling](https://github.com/Paraphern/rugsnare/blob/pilot/comment-consent/bot/PILOT.md)

## Preview before installation

Run with Node 22 or 24 in a disposable checkout. No GitHub token is needed. The first command inside bot installs the pinned dependency. The preview runs offline.

    git clone --depth 1 --branch pilot/comment-consent https://github.com/Paraphern/rugsnare.git
    cd rugsnare/bot
    npm ci --ignore-scripts --no-audit
    node preview.mjs

The built-in demo shows one rejected response and the clean recovery. For your own files use `node preview.mjs base.json candidate.json`. Exit codes are 0 for no tracked change, 1 for breaking evidence, 2 for incomplete evidence or invalid input, 3 for changes requiring review. The demo exits 0 after printing both examples.

## Request one comment pilot

First get a public JSON result. To signal interest, set `publishReviewComment` to true and add `"commentPilot":{"repository":"OWNER/REPOSITORY","pullRequest":123}` on the default branch with your exact public repository and PR number. Copying another repository's configuration does not opt you in. External signals are counted for preview only. [Send feedback or request a reviewed pilot](https://github.com/Paraphern/rugsnare/issues/new?title=Independent%20review%20pilot%20%E2%80%94%20compatibility%20results&body=Public%20PR%20URL%20(optional)%3A%0AMode%3A%20offline%20preview%20%2F%20installed%20JSON%20%2F%20request%20a%20comment%20pilot%0AExpected%20vs%20observed%20before%20and%20after%20restoring%20the%20sample%3A%0AUnchanged%20control%3A%0AFor%20a%20comment%20pilot%20only%3A%20confirm%20you%20maintain%20the%20selected%20repository%2C%20identify%20one%20public%20PR%20and%20link%20its%20AI%20contribution%20policy.%0ADo%20not%20paste%20arguments%2C%20responses%2C%20private%20URLs%20or%20credentials.). Check existing issues first. The operator checks owner consent and contribution rules separately. No scheduled third-party comments are enabled. Remove the flag to withdraw. The demo checks consent again immediately before writing.
