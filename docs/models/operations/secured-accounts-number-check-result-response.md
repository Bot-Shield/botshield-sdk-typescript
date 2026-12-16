# SecuredAccountsNumberCheckResultResponse

Result. NOTE: handler errors also arrive here (HTTP 200) as data.error. Codes: `api_key_required` / `invalid_api_key` (401), `partner_not_found` (403), `request_id_required` (400), `not_found` (404: no check with that id for your company in this key's environment), `unavailable` (503, try again).

## Example Usage

```typescript
import { SecuredAccountsNumberCheckResultResponse } from "botshield-sdk/models/operations";

let value: SecuredAccountsNumberCheckResultResponse = {
  data: {},
};
```

## Fields

| Field                                                                                                                   | Type                                                                                                                    | Required                                                                                                                | Description                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `data`                                                                                                                  | [operations.SecuredAccountsNumberCheckResultData](../../models/operations/secured-accounts-number-check-result-data.md) | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |