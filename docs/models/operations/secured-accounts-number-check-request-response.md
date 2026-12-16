# SecuredAccountsNumberCheckRequestResponse

Result. NOTE: handler errors also arrive here (HTTP 200) as data.error. Codes: `api_key_required` / `invalid_api_key` (401), `partner_not_found` (403), `presence_requires_user_ref` / `notarize_ref_must_be_stable` / `return_url_invalid` (400), `return_url_not_registered` (403, production keys: the address must be on a domain your company verified), `not_linked` (404: no live Secured Account for that member in this environment), `unavailable` (503, try again).

## Example Usage

```typescript
import { SecuredAccountsNumberCheckRequestResponse } from "botshield-sdk/models/operations";

let value: SecuredAccountsNumberCheckRequestResponse = {
  data: {},
};
```

## Fields

| Field                                                                                                                     | Type                                                                                                                      | Required                                                                                                                  | Description                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `data`                                                                                                                    | [operations.SecuredAccountsNumberCheckRequestData](../../models/operations/secured-accounts-number-check-request-data.md) | :heavy_check_mark:                                                                                                        | N/A                                                                                                                       |