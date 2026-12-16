# SecuredAccountsNumberCheckRequestDataData

## Example Usage

```typescript
import { SecuredAccountsNumberCheckRequestDataData } from "botshield-sdk/models/operations";

let value: SecuredAccountsNumberCheckRequestDataData = {
  requestId: "627a155f-9b8b-4d44-95fb-415cca10d713",
  expiresAt: new Date("2025-10-21T16:47:56.283Z"),
  openUrl: "https://another-adrenalin.org",
};
```

## Fields

| Field                                                                                                                            | Type                                                                                                                             | Required                                                                                                                         | Description                                                                                                                      |
| -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `requestId`                                                                                                                      | *string*                                                                                                                         | :heavy_check_mark:                                                                                                               | The one-time id for this check. Read the answer with `secured-accounts/number-check-result`.                                     |
| `expiresAt`                                                                                                                      | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                    | :heavy_check_mark:                                                                                                               | Five minutes from now. After this the check reads `expired`.                                                                     |
| `openUrl`                                                                                                                        | *string*                                                                                                                         | :heavy_check_mark:                                                                                                               | Open this for the member: the BotShield app, where they confirm with their passkey. They come back to `return_url?request_id=…`. |