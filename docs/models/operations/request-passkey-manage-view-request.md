# RequestPasskeyManageViewRequest

## Example Usage

```typescript
import { RequestPasskeyManageViewRequest } from "botshield-sdk/models/operations";

let value: RequestPasskeyManageViewRequest = {
  requestId: "<id>",
  challengeId: "843eef86-d54c-4c5f-b4ee-e4a40cd2e54a",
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
};
```

## Fields

| Field                                                                                                                                                                                                 | Type                                                                                                                                                                                                  | Required                                                                                                                                                                                              | Description                                                                                                                                                                                           |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `requestId`                                                                                                                                                                                           | *string*                                                                                                                                                                                              | :heavy_check_mark:                                                                                                                                                                                    | A Manage Passkey request id: create-verification-link with `purpose: 'passkey_manage'` (server to server).                                                                                            |
| `challengeId`                                                                                                                                                                                         | *string*                                                                                                                                                                                              | :heavy_check_mark:                                                                                                                                                                                    | From manageOptions for this action. Single use.                                                                                                                                                       |
| `response`                                                                                                                                                                                            | [models.InlinePasskeyAssertion](../../models/inline-passkey-assertion.md)                                                                                                                             | :heavy_check_mark:                                                                                                                                                                                    | WebAuthn AuthenticationResponseJSON (base64url strings) — the result of navigator.credentials.get(), serialized (e.g. PublicKeyCredential.toJSON() or @simplewebauthn/browser startAuthentication()). |