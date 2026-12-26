# AttuneMail for Node.js

Use the AttuneMail API from JavaScript or TypeScript. The client uses native Fetch and ships TypeScript declarations. Run it on a server so your API keys stay private.

## Install from GitHub

Use a supported Node.js release with native Fetch, npm and Git. Allow npm’s package build step to compile the TypeScript sources.

```sh
npm install git+https://github.com/AttuneMailHQ/attunemail-node.git
```

Import `Configuration` and `WorkspaceApi` from `@attunemail/sdk`. For reproducible installs, append `#` and a full commit SHA to the Git URL.

## Read and edit one email

1. In AttuneMail, open a campaign draft or a workflow email draft. Choose **Edit with your AI** and copy the link. Use its final `em_` ID.
2. Create a `Configuration` with the matching **Edit email content** key as `accessToken`. Give that configuration to `WorkspaceApi`. Supply only one credential. Keep redirects disabled with the `redirect` request option set to `error`.
3. Call `getEmail` with the `id` property. Its `data` can also represent a delivery. Check for `saveToken` before using draft fields in TypeScript.
4. Call `updateEmail` with `id` and `updateEmailRequest`. Include the latest `saveToken`, a unique `requestId` and the fields you are changing. Omit `html` for a subject edit. A body edit replaces the complete HTML.
5. Read the email again. If a request timed out, reuse its ID only for an identical retry. After a conflict, read the latest version before editing.

A save updates the draft. Sending mail and applying a workflow are separate actions.

## Explore the client

| Task | Generated API |
| --- | --- |
| Read customers, work with drafts and manage tasks | [WorkspaceApi](src/apis/WorkspaceApi.ts) |
| Record customer events | [CustomerEventsApi](src/apis/CustomerEventsApi.ts) |
| Synchronize contacts | [ContactSyncApi](src/apis/ContactSyncApi.ts) |
| Use the Model Context Protocol | [MCPApi](src/apis/MCPApi.ts) |

Use a separate configuration for each permission. For unsigned customer events, set only `accessToken`. For signed requests, sign the exact bytes of the transmitted body. Check [authentication and endpoint requirements](https://www.attunemail.com/docs/api-reference).

Generated from the [public OpenAPI specification](https://www.attunemail.com/openapi.json) using OpenAPI Generator’s `typescript-fetch` target. [SDK index and generator settings](https://github.com/AttuneMailHQ/attunemail-sdks).
