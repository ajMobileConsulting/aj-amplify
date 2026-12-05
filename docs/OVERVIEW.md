# aj-amplify - Overview

Repo owner: ajMobileConsulting (Lou, Digital Done 4 You). Last updated 2026-12-05 by Claude.

## Status

Reference. All commits on 2025-10-03 (last: "hoping to finally see ui in amplify").

Lou (2026-12-04) asked to keep old and practice repos, not archive them: "some projects we can finish and polish together for iOS review when needed". If this one is picked up, the same iOS standards as the active apps apply (tests, zero warnings, HIG, App Review rules).

## What it is

An AWS Amplify (Gen 2) backend test with auth, data and storage, a GitHub Action to publish to Amplify, and an iOS `VideoUpload` app.

| Question | Answer |
|---|---|
| Who it's for | Lou, learning AWS Amplify (October 2025). |
| Why it exists | Productivity / learning. Later work moved to `videoUploader-amplify`. |
| Tech | AWS Amplify Gen 2 (`@aws-amplify/backend`), TypeScript, Swift/SwiftUI. |
| Services / data | AWS Amplify, Cognito, AppSync/DynamoDB, S3 (names only). Whether the AWS app still exists is unknown. |
| Where it runs live | Unknown (AWS Amplify app state not checked). |

## File map

| Path | What |
|---|---|
| `amplify/` | Backend: auth, data, storage (`backend.ts`) |
| `.github/workflows/amplify.yml` | Publish to Amplify (test) |
| `VideoUpload/` | iOS app |
| `index.html` | Test page |

## More

- [ROADMAP.md](ROADMAP.md) - what is next (no active work)
