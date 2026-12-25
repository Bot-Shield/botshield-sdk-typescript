# InlinePasskey

## Overview

### Available Operations

* [getOptions](#getoptions) - Start the inline passkey for one request
* [complete](#complete) - Finish the inline passkey for one request
* [manageOptions](#manageoptions) - Start one Manage Passkey action
* [managePasskeys](#managepasskeys) - List the person's passkeys
* [removePasskey](#removepasskey) - Remove one passkey

## getOptions

Partner inline lane, step 1. Returns WebAuthn request options whose `allowCredentials` are the passkeys of the ONE BotShield ID this request is for (the id it was issued for, else the active link for its `partner_user_ref`), or the app fallback. Public — no API key; the request_id is the credential. Works for gate requests and BotShield Action requests (`act`); refuses an Age Gate.

Wire: HTTP 200 with the result at `data.data`; a refusal at `data.error`.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="RequestPasskeyOptions" method="post" path="/request/passkey-options" -->
```typescript
import { BotShield } from "botshield-sdk";

const botShield = new BotShield();

async function run() {
  const result = await botShield.inlinePasskey.getOptions({
    requestId: "req_8c1e…",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BotShieldCore } from "botshield-sdk/core.js";
import { inlinePasskeyGetOptions } from "botshield-sdk/funcs/inline-passkey-get-options.js";

// Use `BotShieldCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const botShield = new BotShieldCore();

async function run() {
  const res = await inlinePasskeyGetOptions(botShield, {
    requestId: "req_8c1e…",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("inlinePasskeyGetOptions failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.RequestPasskeyOptionsRequest](../../models/operations/request-passkey-options-request.md)                                                                          | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.RequestPasskeyOptionsResponse](../../models/operations/request-passkey-options-response.md)\>**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| errors.InvalidInputError     | 400                          | application/json             |
| errors.ErrorResponse         | 500                          | application/json             |
| errors.BotShieldDefaultError | 4XX, 5XX                     | \*/\*                        |

## complete

Partner inline lane, step 2. Verifies the assertion against the challenge bound to THIS request and its one BotShield ID (user verification required), then runs the same completion as the BotShield app (token minted, partner webhook, gate / act events). Returns `{ outcome, code? }` only. The challenge is single use and is burned on every path.

Wire: HTTP 200 with the result at `data.data`; a refusal at `data.error`.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="RequestPasskeyComplete" method="post" path="/request/passkey-complete" -->
```typescript
import { BotShield } from "botshield-sdk";

const botShield = new BotShield();

async function run() {
  const result = await botShield.inlinePasskey.complete({
    requestId: "<id>",
    challengeId: "397a5320-6267-41ce-932c-af68ff966ad9",
    response: {
      id: "<id>",
      rawId: "<id>",
      type: "public-key",
      response: {
        clientDataJSON: "<value>",
        authenticatorData: "<value>",
        signature: "<value>",
      },
    },
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BotShieldCore } from "botshield-sdk/core.js";
import { inlinePasskeyComplete } from "botshield-sdk/funcs/inline-passkey-complete.js";

// Use `BotShieldCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const botShield = new BotShieldCore();

async function run() {
  const res = await inlinePasskeyComplete(botShield, {
    requestId: "<id>",
    challengeId: "397a5320-6267-41ce-932c-af68ff966ad9",
    response: {
      id: "<id>",
      rawId: "<id>",
      type: "public-key",
      response: {
        clientDataJSON: "<value>",
        authenticatorData: "<value>",
        signature: "<value>",
      },
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("inlinePasskeyComplete failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.RequestPasskeyCompleteRequest](../../models/operations/request-passkey-complete-request.md)                                                                        | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.RequestPasskeyCompleteResponse](../../models/operations/request-passkey-complete-response.md)\>**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| errors.InvalidInputError     | 400                          | application/json             |
| errors.ErrorResponse         | 500                          | application/json             |
| errors.BotShieldDefaultError | 4XX, 5XX                     | \*/\*                        |

## manageOptions

Manage Passkey, step 1. Returns WebAuthn request options for ONE action on a Manage Passkey request: `view` (list the person's passkeys) or `remove` (with the `credential_id` to remove). The challenge is bound to this request, this action and (for remove) this passkey, and owned by the BotShield ID your company's active link names for the request's `partner_user_ref`; `allowCredentials` are that ID's passkeys. Public: no API key; the request_id is the credential. Refusals: `not_enabled`, `not_manage_request`, `not_linked`, `no_passkey`, `not_found`, `last_passkey` (remove: the last passkey of an ID with any link is never removed), `request_*` (unknown, closed or expired).

Wire: HTTP 200 with the result at `data.data`; a refusal at `data.error`.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="RequestPasskeyManageOptions" method="post" path="/request/passkey-manage-options" -->
```typescript
import { BotShield } from "botshield-sdk";

const botShield = new BotShield();

async function run() {
  const result = await botShield.inlinePasskey.manageOptions({
    requestId: "<id>",
    action: "view",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BotShieldCore } from "botshield-sdk/core.js";
import { inlinePasskeyManageOptions } from "botshield-sdk/funcs/inline-passkey-manage-options.js";

// Use `BotShieldCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const botShield = new BotShieldCore();

async function run() {
  const res = await inlinePasskeyManageOptions(botShield, {
    requestId: "<id>",
    action: "view",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("inlinePasskeyManageOptions failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.RequestPasskeyManageOptionsRequest](../../models/operations/request-passkey-manage-options-request.md)                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.RequestPasskeyManageOptionsResponse](../../models/operations/request-passkey-manage-options-response.md)\>**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| errors.BotShieldDefaultError | 4XX, 5XX                     | \*/\*                        |

## managePasskeys

Manage Passkey, `view`. Send the person's fresh passkey answer (user verification required) over a `view` challenge; returns that BotShield ID's passkeys. Never a session, a token or the BotShield ID. Public: no API key. Refusals: `not_enabled`, `challenge_expired`, `wrong_identity`, `assertion_invalid`, `user_not_verified`, `wrong_app`, `not_manage_request`, `not_linked`, `request_*`.

Wire: HTTP 200 with the result at `data.data`; a refusal at `data.error`.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="RequestPasskeyManageView" method="post" path="/request/passkey-manage-view" -->
```typescript
import { BotShield } from "botshield-sdk";

const botShield = new BotShield();

async function run() {
  const result = await botShield.inlinePasskey.managePasskeys({
    requestId: "<id>",
    challengeId: "75c94224-f66d-4c5d-b72a-ced1d4cdca95",
    response: {
      id: "<id>",
      rawId: "<id>",
      type: "public-key",
      response: {
        clientDataJSON: "<value>",
        authenticatorData: "<value>",
        signature: "<value>",
      },
    },
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BotShieldCore } from "botshield-sdk/core.js";
import { inlinePasskeyManagePasskeys } from "botshield-sdk/funcs/inline-passkey-manage-passkeys.js";

// Use `BotShieldCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const botShield = new BotShieldCore();

async function run() {
  const res = await inlinePasskeyManagePasskeys(botShield, {
    requestId: "<id>",
    challengeId: "75c94224-f66d-4c5d-b72a-ced1d4cdca95",
    response: {
      id: "<id>",
      rawId: "<id>",
      type: "public-key",
      response: {
        clientDataJSON: "<value>",
        authenticatorData: "<value>",
        signature: "<value>",
      },
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("inlinePasskeyManagePasskeys failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.RequestPasskeyManageViewRequest](../../models/operations/request-passkey-manage-view-request.md)                                                                   | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.RequestPasskeyManageViewResponse](../../models/operations/request-passkey-manage-view-response.md)\>**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| errors.BotShieldDefaultError | 4XX, 5XX                     | \*/\*                        |

## removePasskey

Manage Passkey, `remove`. Send the person's fresh passkey answer (user verification required) over a `remove` challenge for that `credential_id`; that one passkey is removed. The last passkey of a BotShield ID with any link is never removed (`last_passkey`), so a removal can never leave an account without a passkey. Public: no API key. Refusals: `not_enabled`, `last_passkey`, `not_found`, `challenge_expired`, `wrong_identity`, `assertion_invalid`, `user_not_verified`, `wrong_app`, `not_manage_request`, `not_linked`, `request_*`.

Wire: HTTP 200 with the result at `data.data`; a refusal at `data.error`.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="RequestPasskeyRemove" method="post" path="/request/passkey-remove" -->
```typescript
import { BotShield } from "botshield-sdk";

const botShield = new BotShield();

async function run() {
  const result = await botShield.inlinePasskey.removePasskey({
    requestId: "<id>",
    challengeId: "5df7f253-e05e-47d2-ab5f-67232f788deb",
    response: {
      id: "<id>",
      rawId: "<id>",
      type: "public-key",
      response: {
        clientDataJSON: "<value>",
        authenticatorData: "<value>",
        signature: "<value>",
      },
    },
    credentialId: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { BotShieldCore } from "botshield-sdk/core.js";
import { inlinePasskeyRemovePasskey } from "botshield-sdk/funcs/inline-passkey-remove-passkey.js";

// Use `BotShieldCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const botShield = new BotShieldCore();

async function run() {
  const res = await inlinePasskeyRemovePasskey(botShield, {
    requestId: "<id>",
    challengeId: "5df7f253-e05e-47d2-ab5f-67232f788deb",
    response: {
      id: "<id>",
      rawId: "<id>",
      type: "public-key",
      response: {
        clientDataJSON: "<value>",
        authenticatorData: "<value>",
        signature: "<value>",
      },
    },
    credentialId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("inlinePasskeyRemovePasskey failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.RequestPasskeyRemoveRequest](../../models/operations/request-passkey-remove-request.md)                                                                            | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.RequestPasskeyRemoveResponse](../../models/operations/request-passkey-remove-response.md)\>**

### Errors

| Error Type                   | Status Code                  | Content Type                 |
| ---------------------------- | ---------------------------- | ---------------------------- |
| errors.BotShieldDefaultError | 4XX, 5XX                     | \*/\*                        |