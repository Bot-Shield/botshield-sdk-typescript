# RequestPasskeyRemoveRequest

## Example Usage

```typescript
import { RequestPasskeyRemoveRequest } from "botshield-sdk/models/operations";

let value: RequestPasskeyRemoveRequest = {
  requestId: "<id>",
  challengeId: "c93e3397-8bb9-4caf-b05b-49ddd6f80a29",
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
};
```

## Fields

| Field                                                                                                                                                                                                 | Type                                                                                                                                                                                                  | Required                                                                                                                                                                                              | Description                                                                                                                                                                                           |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `requestId`                                                                                                                                                                                           | *string*                                                                                                                                                                                              | :heavy_check_mark:                                                                                                                                                                                    | A Manage Passkey request id: create-verification-link with `purpose: 'passkey_manage'` (server to server).                                                                                            |
| `challengeId`                                                                                                                                                                                         | *string*                                                                                                                                                                                              | :heavy_check_mark:                                                                                                                                                                                    | From manageOptions for this action. Single use.                                                                                                                                                       |
| `response`                                                                                                                                                                                            | [models.InlinePasskeyAssertion](../../models/inline-passkey-assertion.md)                                                                                                                             | :heavy_check_mark:                                                                                                                                                                                    | WebAuthn AuthenticationResponseJSON (base64url strings) — the result of navigator.credentials.get(), serialized (e.g. PublicKeyCredential.toJSON() or @simplewebauthn/browser startAuthentication()). |
| `credentialId`                                                                                                                                                                                        | *string*                                                                                                                                                                                              | :heavy_check_mark:                                                                                                                                                                                    | The same passkey named in manageOptions.                                                                                                                                                              |