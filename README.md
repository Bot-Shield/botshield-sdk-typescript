# botshield-sdk

Official TypeScript SDK for **[BotShield](https://botshield.ai)** — privacy-first human verification. A visitor proves a real person is present with the passkey already on their phone; your site learns only that the check passed. No PII, no CAPTCHA, no birthdates.

[![npm](https://img.shields.io/npm/v/botshield-sdk?style=for-the-badge&labelColor=f3f4f6&color=147baa)](https://www.npmjs.com/package/botshield-sdk)
[![Docs](https://img.shields.io/badge/DOCS-docs.botshield.ai-147baa?style=for-the-badge&labelColor=f3f4f6)](https://docs.botshield.ai)
[![License: MIT](https://img.shields.io/badge/LICENSE_//_MIT-3b5bdb?style=for-the-badge&labelColor=eff6ff)](./LICENSE)
[![Built by Speakeasy](https://img.shields.io/badge/Built_by-SPEAKEASY-374151?style=for-the-badge&labelColor=f3f4f6)](https://www.speakeasy.com/?utm_source=botshield-sdk&utm_campaign=typescript)

**Links:** [Website](https://botshield.ai) · [Documentation](https://docs.botshield.ai) · [API reference](https://docs.botshield.ai/api-reference/overview) · [Developer Console](https://console.botshield.ai) (free plan, 1 gate) · [Live demos](https://demo.botshield.ai) · [Feedback & roadmap](https://github.com/Bot-Shield/feedback)

## Quickstart

Most integrations need only the browser widget. Get a site key in the [Console](https://console.botshield.ai), then:

```html
<script src="https://cdn.botshield.ai/sdk.js"></script>

<botshield-verify
  site-key="pk_live_…"
  scope="checkout"
  checkout-label="Complete purchase">
</botshield-verify>

<script>
  document.querySelector('botshield-verify')
    .addEventListener('botshield:success', (e) => {
      // e.detail.token — hand it to your server and confirm it there
    });
</script>
```

On your server, confirm the token with this SDK (`census.verifyToken`) before trusting it. Gates, age checks, Trusted Accounts and Agents Ask are configured in the Console and documented at [docs.botshield.ai](https://docs.botshield.ai): [BotShield Gate](https://docs.botshield.ai/gate/overview) · [Trusted Accounts](https://docs.botshield.ai/trusted-accounts/overview) · [Agents Ask](https://docs.botshield.ai/agents-ask/overview).

> [!NOTE]
> The SDK is generated from the BotShield OpenAPI spec by Speakeasy. Everything below this line is the generated reference.

<!-- Start Summary [summary] -->
## Summary

BotShield API: Human presence verification protocol.

**BotShield Human Verification** — a BotShield Gate (checkout, sign-up, any action moment) asks whether a live human is present. The client pre-check returns the two-result-state contract `result_state: human_verified | unavailable`; when presence is required the person confirms with their passkey in the BotShield app and the gate receives an ES256 attestation JWT, verifiable against the public JWKS at /.well-known/jwks.json. No identity crosses the boundary.

**Agents Ask** — an agent proposes an action; the human confirms in the BotShield app and BotShield signs a Proof of Resolution JWT.

**Frontend:** load the BotShield client script from https://cdn.botshield.ai/sdk.js and place the botshield-verify element.

**Backend SDK:** install `botshield-sdk` from npm and use `client.census.*`, `client.verification.*`, `client.actions.*`.

**Response envelope:** every operation answers HTTP 200 with `{ data: ... }`. Most carry the result one level deeper (`data.data`); `logout` and `verification/status` carry it directly. Handler errors are also HTTP 200 — `data.error = { message, statusCode }` — so check `data.error` before reading a result. HTTP 400 is reserved for input validation (`InvalidInputError`), 500 for unhandled failures.

**Alias window (2026-10-15 → 2027-01-15):** renamed wire symbols are dual-served — old names accepted on input and emitted beside the new until the sunset; any response where an alias was used carries `Deprecation`, `Sunset` and `Link` headers and `data._deprecation`. Changelog: https://docs.botshield.ai/changelog/alias-window
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [botshield-sdk](#botshield-sdk)
  * [Quickstart](#quickstart)
  * [SDK Installation](#sdk-installation)
  * [Requirements](#requirements)
  * [SDK Example Usage](#sdk-example-usage)
  * [Authentication](#authentication)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Standalone functions](#standalone-functions)
  * [Retries](#retries)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
  * [Custom HTTP Client](#custom-http-client)
  * [Debugging](#debugging)
* [Development](#development)
  * [Maturity](#maturity)
  * [Contributions](#contributions)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

The SDK can be installed with either [npm](https://www.npmjs.com/), [pnpm](https://pnpm.io/), [bun](https://bun.sh/) or [yarn](https://classic.yarnpkg.com/en/) package managers.

### NPM

```bash
npm add botshield-sdk
```

### PNPM

```bash
pnpm add botshield-sdk
```

### Bun

```bash
bun add botshield-sdk
```

### Yarn

```bash
yarn add botshield-sdk
```

> [!NOTE]
> This package is published with CommonJS and ES Modules (ESM) support.


### Model Context Protocol (MCP) Server

This SDK is also an installable MCP server where the various SDK methods are
exposed as tools that can be invoked by AI applications.

> Node.js v20 or greater is required to run the MCP server from npm.

<details>
<summary>Claude installation steps</summary>

Add the following server definition to your `claude_desktop_config.json` file:

```json
{
  "mcpServers": {
    "BotShield": {
      "command": "npx",
      "args": [
        "-y", "--package", "botshield-sdk",
        "--",
        "mcp", "start",
        "--agent-key-auth", "...",
        "--agent-key-auth1", "..."
      ]
    }
  }
}
```

</details>

<details>
<summary>Cursor installation steps</summary>

Create a `.cursor/mcp.json` file in your project root with the following content:

```json
{
  "mcpServers": {
    "BotShield": {
      "command": "npx",
      "args": [
        "-y", "--package", "botshield-sdk",
        "--",
        "mcp", "start",
        "--agent-key-auth", "...",
        "--agent-key-auth1", "..."
      ]
    }
  }
}
```

</details>

You can also run MCP servers as a standalone binary with no additional dependencies. You must pull these binaries from available Github releases:

```bash
curl -L -o mcp-server \
    https://github.com/{org}/{repo}/releases/download/{tag}/mcp-server-bun-darwin-arm64 && \
chmod +x mcp-server
```

If the repo is a private repo you must add your Github PAT to download a release `-H "Authorization: Bearer {GITHUB_PAT}"`.


```json
{
  "mcpServers": {
    "Todos": {
      "command": "./DOWNLOAD/PATH/mcp-server",
      "args": [
        "start"
      ]
    }
  }
}
```

For a full list of server arguments, run:

```sh
npx -y --package botshield-sdk -- mcp start --help
```
<!-- End SDK Installation [installation] -->

<!-- Start Requirements [requirements] -->
## Requirements

For supported JavaScript runtimes, please consult [RUNTIMES.md](RUNTIMES.md).
<!-- End Requirements [requirements] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```typescript
import { BotShield } from "botshield-sdk";

const botShield = new BotShield();

async function run() {
  const result = await botShield.census.createSession({
    apiKeyAuth: "<YOUR_API_KEY_HERE>",
  }, {});

  console.log(result);
}

run();

```
<!-- End SDK Example Usage [usage] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security schemes globally:

| Name            | Type   | Scheme  |
| --------------- | ------ | ------- |
| `agentKeyAuth`  | apiKey | API key |
| `agentKeyAuth1` | apiKey | API key |

You can set the security parameters through the `security` optional parameter when initializing the SDK client instance. The selected scheme will be used by default to authenticate with the API for all operations that support it. For example:
```typescript
import { BotShield } from "botshield-sdk";

const botShield = new BotShield({
  security: {
    agentKeyAuth: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await botShield.actions.proposeAction({
    requestId: "362873d8-19a4-46e6-b883-916c05dd0283",
    phoneNumber: "+1 415 555 0142",
    action: {
      summaryTitle: "<value>",
      summaryDetail: {
        label: "TOTAL",
        value: "$100.90",
      },
      category: "travel.book",
    },
  });

  console.log(result);
}

run();

```

### Per-Operation Security Schemes

Some operations in this SDK require the security scheme to be specified at the request level. For example:
```typescript
import { BotShield } from "botshield-sdk";

const botShield = new BotShield();

async function run() {
  const result = await botShield.census.createSession({
    apiKeyAuth: "<YOUR_API_KEY_HERE>",
  }, {});

  console.log(result);
}

run();

```
<!-- End Authentication [security] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [Actions](docs/sdks/actions/README.md)

* [verifyResolution](docs/sdks/actions/README.md#verifyresolution) - Check a Proof of Resolution (works once)
* [authorizeTool](docs/sdks/actions/README.md#authorizetool) - Authorize one protected tool call (works once)
* [proposeAction](docs/sdks/actions/README.md#proposeaction) - Propose an action for human confirmation
* [checkActionStatus](docs/sdks/actions/README.md#checkactionstatus) - Check action proposal status
* [cancelAction](docs/sdks/actions/README.md#cancelaction) - Cancel a queued action proposal

### [Census](docs/sdks/census/README.md)

* [createSession](docs/sdks/census/README.md#createsession) - Create a grant token
* [createVerificationLink](docs/sdks/census/README.md#createverificationlink) - Create a verification request
* [verifyToken](docs/sdks/census/README.md#verifytoken) - Validate a verification token
* [~~storeSignal~~](docs/sdks/census/README.md#storesignal) - Store a Signal Pixel bot score :warning: **Deprecated**
* [~~validateSignal~~](docs/sdks/census/README.md#validatesignal) - Validate a signal token :warning: **Deprecated**
* [getPartnerConfig](docs/sdks/census/README.md#getpartnerconfig) - Get partner configuration
* [revokeVerification](docs/sdks/census/README.md#revokeverification) - Revoke a pending verification
* [logout](docs/sdks/census/README.md#logout) - Revoke a grant token
* [confirmLink](docs/sdks/census/README.md#confirmlink) - Confirm a pending link
* [updateLink](docs/sdks/census/README.md#updatelink) - Update a verified account's sign-in
* [sendByNumber](docs/sdks/census/README.md#sendbynumber) - Send a request to verify by phone number

### [Gates](docs/sdks/gates/README.md)

* [create](docs/sdks/gates/README.md#create) - Place a gate
* [activate](docs/sdks/gates/README.md#activate) - Activate a gate
* [close](docs/sdks/gates/README.md#close) - Close a gate
* [extend](docs/sdks/gates/README.md#extend) - Extend a gate's window
* [cancel](docs/sdks/gates/README.md#cancel) - Cancel a gate
* [get](docs/sdks/gates/README.md#get) - Get a gate
* [list](docs/sdks/gates/README.md#list) - List gates

#### [Gates.Actions](docs/sdks/gatesactions/README.md)

* [create](docs/sdks/gatesactions/README.md#create) - Place a BotShield Action
* [list](docs/sdks/gatesactions/README.md#list) - List BotShield Actions
* [setState](docs/sdks/gatesactions/README.md#setstate) - Turn a BotShield Action on or off
* [update](docs/sdks/gatesactions/README.md#update) - Rename a BotShield Action, or mark it staff can send
* [request](docs/sdks/gatesactions/README.md#request) - Ask a linked person to confirm an action
* [requestStatus](docs/sdks/gatesactions/README.md#requeststatus) - Where an action request stands
* [requestCancel](docs/sdks/gatesactions/README.md#requestcancel) - Withdraw an action request

### [InlinePasskey](docs/sdks/inlinepasskey/README.md)

* [getOptions](docs/sdks/inlinepasskey/README.md#getoptions) - Start the inline passkey for one request
* [complete](docs/sdks/inlinepasskey/README.md#complete) - Finish the inline passkey for one request
* [manageOptions](docs/sdks/inlinepasskey/README.md#manageoptions) - Start one Manage Passkey action
* [managePasskeys](docs/sdks/inlinepasskey/README.md#managepasskeys) - List the person's passkeys
* [removePasskey](docs/sdks/inlinepasskey/README.md#removepasskey) - Remove one passkey

### [Recovery](docs/sdks/recovery/README.md)

* [exchange](docs/sdks/recovery/README.md#exchange) - Redeem a recovery code
* [otherRoute](docs/sdks/recovery/README.md#otherroute) - Report another sign-in reset

### [SecuredAccounts](docs/sdks/securedaccounts/README.md)

* [list](docs/sdks/securedaccounts/README.md#list) - List Secured Accounts
* [checkNumber](docs/sdks/securedaccounts/README.md#checknumber) - Check a member's number against their BotShield
* [requestNumberCheck](docs/sdks/securedaccounts/README.md#requestnumbercheck) - Start a number check in the BotShield app
* [getNumberCheckResult](docs/sdks/securedaccounts/README.md#getnumbercheckresult) - Read a number check's answer
* [revoke](docs/sdks/securedaccounts/README.md#revoke) - Revoke a Secured Account
* [getStatus](docs/sdks/securedaccounts/README.md#getstatus) - Get Secured Account status

### [SignIn](docs/sdks/signin/README.md)

* [request](docs/sdks/signin/README.md#request) - Ask for a passkey sign-in
* [confirm](docs/sdks/signin/README.md#confirm) - Redeem a passkey sign-in

### [Verification](docs/sdks/verification/README.md)

* [getStatus](docs/sdks/verification/README.md#getstatus) - Check verification status

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Standalone functions [standalone-funcs] -->
## Standalone functions

All the methods listed above are available as standalone functions. These
functions are ideal for use in applications running in the browser, serverless
runtimes or other environments where application bundle size is a primary
concern. When using a bundler to build your application, all unused
functionality will be either excluded from the final bundle or tree-shaken away.

To read more about standalone functions, check [FUNCTIONS.md](./FUNCTIONS.md).

<details>

<summary>Available standalone functions</summary>

- [`actionsAuthorizeTool`](docs/sdks/actions/README.md#authorizetool) - Authorize one protected tool call (works once)
- [`actionsCancelAction`](docs/sdks/actions/README.md#cancelaction) - Cancel a queued action proposal
- [`actionsCheckActionStatus`](docs/sdks/actions/README.md#checkactionstatus) - Check action proposal status
- [`actionsProposeAction`](docs/sdks/actions/README.md#proposeaction) - Propose an action for human confirmation
- [`actionsVerifyResolution`](docs/sdks/actions/README.md#verifyresolution) - Check a Proof of Resolution (works once)
- [`censusConfirmLink`](docs/sdks/census/README.md#confirmlink) - Confirm a pending link
- [`censusCreateSession`](docs/sdks/census/README.md#createsession) - Create a grant token
- [`censusCreateVerificationLink`](docs/sdks/census/README.md#createverificationlink) - Create a verification request
- [`censusGetPartnerConfig`](docs/sdks/census/README.md#getpartnerconfig) - Get partner configuration
- [`censusLogout`](docs/sdks/census/README.md#logout) - Revoke a grant token
- [`censusRevokeVerification`](docs/sdks/census/README.md#revokeverification) - Revoke a pending verification
- [`censusSendByNumber`](docs/sdks/census/README.md#sendbynumber) - Send a request to verify by phone number
- [`censusUpdateLink`](docs/sdks/census/README.md#updatelink) - Update a verified account's sign-in
- [`censusVerifyToken`](docs/sdks/census/README.md#verifytoken) - Validate a verification token
- [`gatesActionsCreate`](docs/sdks/gatesactions/README.md#create) - Place a BotShield Action
- [`gatesActionsList`](docs/sdks/gatesactions/README.md#list) - List BotShield Actions
- [`gatesActionsRequest`](docs/sdks/gatesactions/README.md#request) - Ask a linked person to confirm an action
- [`gatesActionsRequestCancel`](docs/sdks/gatesactions/README.md#requestcancel) - Withdraw an action request
- [`gatesActionsRequestStatus`](docs/sdks/gatesactions/README.md#requeststatus) - Where an action request stands
- [`gatesActionsSetState`](docs/sdks/gatesactions/README.md#setstate) - Turn a BotShield Action on or off
- [`gatesActionsUpdate`](docs/sdks/gatesactions/README.md#update) - Rename a BotShield Action, or mark it staff can send
- [`gatesActivate`](docs/sdks/gates/README.md#activate) - Activate a gate
- [`gatesCancel`](docs/sdks/gates/README.md#cancel) - Cancel a gate
- [`gatesClose`](docs/sdks/gates/README.md#close) - Close a gate
- [`gatesCreate`](docs/sdks/gates/README.md#create) - Place a gate
- [`gatesExtend`](docs/sdks/gates/README.md#extend) - Extend a gate's window
- [`gatesGet`](docs/sdks/gates/README.md#get) - Get a gate
- [`gatesList`](docs/sdks/gates/README.md#list) - List gates
- [`inlinePasskeyComplete`](docs/sdks/inlinepasskey/README.md#complete) - Finish the inline passkey for one request
- [`inlinePasskeyGetOptions`](docs/sdks/inlinepasskey/README.md#getoptions) - Start the inline passkey for one request
- [`inlinePasskeyManageOptions`](docs/sdks/inlinepasskey/README.md#manageoptions) - Start one Manage Passkey action
- [`inlinePasskeyManagePasskeys`](docs/sdks/inlinepasskey/README.md#managepasskeys) - List the person's passkeys
- [`inlinePasskeyRemovePasskey`](docs/sdks/inlinepasskey/README.md#removepasskey) - Remove one passkey
- [`recoveryExchange`](docs/sdks/recovery/README.md#exchange) - Redeem a recovery code
- [`recoveryOtherRoute`](docs/sdks/recovery/README.md#otherroute) - Report another sign-in reset
- [`securedAccountsCheckNumber`](docs/sdks/securedaccounts/README.md#checknumber) - Check a member's number against their BotShield
- [`securedAccountsGetNumberCheckResult`](docs/sdks/securedaccounts/README.md#getnumbercheckresult) - Read a number check's answer
- [`securedAccountsGetStatus`](docs/sdks/securedaccounts/README.md#getstatus) - Get Secured Account status
- [`securedAccountsList`](docs/sdks/securedaccounts/README.md#list) - List Secured Accounts
- [`securedAccountsRequestNumberCheck`](docs/sdks/securedaccounts/README.md#requestnumbercheck) - Start a number check in the BotShield app
- [`securedAccountsRevoke`](docs/sdks/securedaccounts/README.md#revoke) - Revoke a Secured Account
- [`signInConfirm`](docs/sdks/signin/README.md#confirm) - Redeem a passkey sign-in
- [`signInRequest`](docs/sdks/signin/README.md#request) - Ask for a passkey sign-in
- [`verificationGetStatus`](docs/sdks/verification/README.md#getstatus) - Check verification status
- ~~[`censusStoreSignal`](docs/sdks/census/README.md#storesignal)~~ - Store a Signal Pixel bot score :warning: **Deprecated**
- ~~[`censusValidateSignal`](docs/sdks/census/README.md#validatesignal)~~ - Validate a signal token :warning: **Deprecated**

</details>
<!-- End Standalone functions [standalone-funcs] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries.  If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API.  However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a retryConfig object to the call:
```typescript
import { BotShield } from "botshield-sdk";

const botShield = new BotShield();

async function run() {
  const result = await botShield.census.createSession(
    {
      apiKeyAuth: "<YOUR_API_KEY_HERE>",
    },
    {},
    {
      retries: {
        strategy: "backoff",
        backoff: {
          initialInterval: 1,
          maxInterval: 50,
          exponent: 1.1,
          maxElapsedTime: 100,
        },
        retryConnectionErrors: false,
      },
    },
  );

  console.log(result);
}

run();

```

If you'd like to override the default retry strategy for all operations that support retries, you can provide a retryConfig at SDK initialization:
```typescript
import { BotShield } from "botshield-sdk";

const botShield = new BotShield({
  retryConfig: {
    strategy: "backoff",
    backoff: {
      initialInterval: 1,
      maxInterval: 50,
      exponent: 1.1,
      maxElapsedTime: 100,
    },
    retryConnectionErrors: false,
  },
});

async function run() {
  const result = await botShield.census.createSession({
    apiKeyAuth: "<YOUR_API_KEY_HERE>",
  }, {});

  console.log(result);
}

run();

```
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

[`BotShieldError`](./src/models/errors/bot-shield-error.ts) is the base class for all HTTP error responses. It has the following properties:

| Property            | Type       | Description                                                                             |
| ------------------- | ---------- | --------------------------------------------------------------------------------------- |
| `error.message`     | `string`   | Error message                                                                           |
| `error.statusCode`  | `number`   | HTTP response status code eg `404`                                                      |
| `error.headers`     | `Headers`  | HTTP response headers                                                                   |
| `error.body`        | `string`   | HTTP body. Can be empty string if no body is returned.                                  |
| `error.rawResponse` | `Response` | Raw HTTP response                                                                       |
| `error.data$`       |            | Optional. Some errors may contain structured data. [See Error Classes](#error-classes). |

### Example
```typescript
import { BotShield } from "botshield-sdk";
import * as errors from "botshield-sdk/models/errors";

const botShield = new BotShield();

async function run() {
  try {
    const result = await botShield.census.createSession({
      apiKeyAuth: "<YOUR_API_KEY_HERE>",
    }, {});

    console.log(result);
  } catch (error) {
    // The base class for HTTP error responses
    if (error instanceof errors.BotShieldError) {
      console.log(error.message);
      console.log(error.statusCode);
      console.log(error.body);
      console.log(error.headers);

      // Depending on the method different errors may be thrown
      if (error instanceof errors.InvalidInputError) {
        console.log(error.data$.message); // string
        console.log(error.data$.input); // { [k: string]: any }
        console.log(error.data$.errors); // InvalidInputErrorError[]
      }
    }
  }
}

run();

```

### Error Classes
**Primary errors:**
* [`BotShieldError`](./src/models/errors/bot-shield-error.ts): The base class for HTTP error responses.
  * [`ErrorResponse`](./src/models/errors/error-response.ts): Internal server error. Status code `500`. *

<details><summary>Less common errors (7)</summary>

<br />

**Network errors:**
* [`ConnectionError`](./src/models/errors/http-client-errors.ts): HTTP client was unable to make a request to a server.
* [`RequestTimeoutError`](./src/models/errors/http-client-errors.ts): HTTP request timed out due to an AbortSignal signal.
* [`RequestAbortedError`](./src/models/errors/http-client-errors.ts): HTTP request was aborted by the client.
* [`InvalidRequestError`](./src/models/errors/http-client-errors.ts): Any input used to create a request is invalid.
* [`UnexpectedClientError`](./src/models/errors/http-client-errors.ts): Unrecognised or unexpected error.


**Inherit from [`BotShieldError`](./src/models/errors/bot-shield-error.ts)**:
* [`InvalidInputError`](./src/models/errors/invalid-input-error.ts): Invalid input. Status code `400`. Applicable to 36 of 46 methods.*
* [`ResponseValidationError`](./src/models/errors/response-validation-error.ts): Type mismatch between the data returned from the server and the structure expected by the SDK. See `error.rawValue` for the raw value and `error.pretty()` for a nicely formatted multi-line string.

</details>

\* Check [the method documentation](#available-resources-and-operations) to see if the error is applicable.
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Select Server by Name

You can override the default server globally by passing a server name to the `server: keyof typeof ServerList` optional parameter when initializing the SDK client instance. The selected server will then be used as the default on the operations that use it. This table lists the names associated with the available servers:

| Name         | Server                                | Description          |
| ------------ | ------------------------------------- | -------------------- |
| `production` | `https://api.botshield.ai/operations` | Production (default) |

#### Example

```typescript
import { BotShield } from "botshield-sdk";

const botShield = new BotShield({
  server: "production",
});

async function run() {
  const result = await botShield.census.createSession({
    apiKeyAuth: "<YOUR_API_KEY_HERE>",
  }, {});

  console.log(result);
}

run();

```

### Override Server URL Per-Client

The default server can also be overridden globally by passing a URL to the `serverURL: string` optional parameter when initializing the SDK client instance. For example:
```typescript
import { BotShield } from "botshield-sdk";

const botShield = new BotShield({
  serverURL: "https://api.botshield.ai/operations",
});

async function run() {
  const result = await botShield.census.createSession({
    apiKeyAuth: "<YOUR_API_KEY_HERE>",
  }, {});

  console.log(result);
}

run();

```
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The TypeScript SDK makes API calls using an `HTTPClient` that wraps the native
[Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API). This
client is a thin wrapper around `fetch` and provides the ability to attach hooks
around the request lifecycle that can be used to modify the request or handle
errors and response.

The `HTTPClient` constructor takes an optional `fetcher` argument that can be
used to integrate a third-party HTTP client or when writing tests to mock out
the HTTP client and feed in fixtures.

The following example shows how to:
- route requests through a proxy server using [undici](https://www.npmjs.com/package/undici)'s ProxyAgent
- use the `"beforeRequest"` hook to add a custom header and a timeout to requests
- use the `"requestError"` hook to log errors

```typescript
import { BotShield } from "botshield-sdk";
import { ProxyAgent } from "undici";
import { HTTPClient } from "botshield-sdk/lib/http";

const dispatcher = new ProxyAgent("http://proxy.example.com:8080");

const httpClient = new HTTPClient({
  // 'fetcher' takes a function that has the same signature as native 'fetch'.
  fetcher: (input, init) =>
    // 'dispatcher' is specific to undici and not part of the standard Fetch API.
    fetch(input, { ...init, dispatcher } as RequestInit),
});

httpClient.addHook("beforeRequest", (request) => {
  const nextRequest = new Request(request, {
    signal: request.signal || AbortSignal.timeout(5000)
  });

  nextRequest.headers.set("x-custom-header", "custom value");

  return nextRequest;
});

httpClient.addHook("requestError", (error, request) => {
  console.group("Request Error");
  console.log("Reason:", `${error}`);
  console.log("Endpoint:", `${request.method} ${request.url}`);
  console.groupEnd();
});

const sdk = new BotShield({ httpClient: httpClient });
```
<!-- End Custom HTTP Client [http-client] -->

<!-- Start Debugging [debug] -->
## Debugging

You can setup your SDK to emit debug logs for SDK requests and responses.

You can pass a logger that matches `console`'s interface as an SDK option.

> [!WARNING]
> Beware that debug logging will reveal secrets, like API tokens in headers, in log messages printed to a console or files. It's recommended to use this feature only during local development and not in production.

```typescript
import { BotShield } from "botshield-sdk";

const sdk = new BotShield({ debugLogger: console });
```
<!-- End Debugging [debug] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->

# Development

## Maturity

This SDK is in beta, and there may be breaking changes between versions without a major version update. Therefore, we recommend pinning usage
to a specific package version. This way, you can install the same version each time without breaking changes unless you are intentionally
looking for the latest version.

## Contributions

While we value open-source contributions to this SDK, this library is generated programmatically. Any manual changes added to internal files will be overwritten on the next generation. 
We look forward to hearing your feedback. Feel free to open a PR or an issue with a proof of concept and we'll do our best to include it in a future release. 

### SDK Created by [Speakeasy](https://www.speakeasy.com/?utm_source=botshield-sdk&utm_campaign=typescript)
