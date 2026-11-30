# SecuredAccountsNumberCheckRequest

## Example Usage

```typescript
import { SecuredAccountsNumberCheckRequest } from "botshield-sdk/models/operations";

let value: SecuredAccountsNumberCheckRequest = {
  platformUserRef: "<value>",
  phoneNumber: "1-654-409-7055 x15300",
};
```

## Fields

| Field                                                                                                                                                    | Type                                                                                                                                                     | Required                                                                                                                                                 | Description                                                                                                                                              |
| -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `platformUserRef`                                                                                                                                        | *string*                                                                                                                                                 | :heavy_check_mark:                                                                                                                                       | Your stable user id for the member (the same `platform_user_ref` you passed when the account was secured). Hashed server-side; never stored or returned. |
| `phoneNumber`                                                                                                                                            | *string*                                                                                                                                                 | :heavy_check_mark:                                                                                                                                       | The number to check, in international format (`+14155550123`). A 10-digit US or Canadian number is also accepted.                                        |