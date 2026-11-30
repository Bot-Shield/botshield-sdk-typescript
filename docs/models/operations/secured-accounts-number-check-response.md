# SecuredAccountsNumberCheckResponse

Result. NOTE: handler errors also arrive here (HTTP 200) as data.error. Codes: `api_key_required` / `invalid_api_key` (401), `partner_not_found` (403), `presence_requires_user_ref` / `notarize_ref_must_be_stable` / `phone_number_required` / `phone_invalid` (400), `unavailable` (503, try again; never a guessed answer).

## Example Usage

```typescript
import { SecuredAccountsNumberCheckResponse } from "botshield-sdk/models/operations";

let value: SecuredAccountsNumberCheckResponse = {
  data: {},
};
```

## Fields

| Field                                                                                                      | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `data`                                                                                                     | [operations.SecuredAccountsNumberCheckData](../../models/operations/secured-accounts-number-check-data.md) | :heavy_check_mark:                                                                                         | N/A                                                                                                        |