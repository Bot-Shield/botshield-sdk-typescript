# RequestPasskeyManageOptionsDataData

## Example Usage

```typescript
import { RequestPasskeyManageOptionsDataData } from "botshield-sdk/models/operations";

let value: RequestPasskeyManageOptionsDataData = {
  options: {
    challenge: "<value>",
    rpId: "botshield.ai",
  },
};
```

## Fields

| Field                                                                                                                            | Type                                                                                                                             | Required                                                                                                                         | Description                                                                                                                      |
| -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `options`                                                                                                                        | [models.InlinePasskeyRequestOptions](../../models/inline-passkey-request-options.md)                                             | :heavy_minus_sign:                                                                                                               | WebAuthn PublicKeyCredentialRequestOptionsJSON (base64url strings). rpId is botshield.ai; userVerification is always `required`. |
| `challengeId`                                                                                                                    | *string*                                                                                                                         | :heavy_minus_sign:                                                                                                               | Send back with managePasskeys or removePasskey. Single use.                                                                      |
| `expiresAt`                                                                                                                      | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                    | :heavy_minus_sign:                                                                                                               | The challenge expires 5 minutes after it is issued.                                                                              |