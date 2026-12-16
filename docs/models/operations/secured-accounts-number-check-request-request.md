# SecuredAccountsNumberCheckRequestRequest

## Example Usage

```typescript
import { SecuredAccountsNumberCheckRequestRequest } from "botshield-sdk/models/operations";

let value: SecuredAccountsNumberCheckRequestRequest = {
  platformUserRef: "<value>",
  returnUrl: "https://genuine-effector.name/",
};
```

## Fields

| Field                                                                                                                                          | Type                                                                                                                                           | Required                                                                                                                                       | Description                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `platformUserRef`                                                                                                                              | *string*                                                                                                                                       | :heavy_check_mark:                                                                                                                             | Your stable user id for the member (the same `platform_user_ref` you passed when the account was secured). Hashed server-side; never returned. |
| `returnUrl`                                                                                                                                    | *string*                                                                                                                                       | :heavy_check_mark:                                                                                                                             | Where BotShield sends the member back, with `request_id` added. An absolute https address on your verified domain.                             |