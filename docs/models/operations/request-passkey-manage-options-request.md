# RequestPasskeyManageOptionsRequest

## Example Usage

```typescript
import { RequestPasskeyManageOptionsRequest } from "botshield-sdk/models/operations";

let value: RequestPasskeyManageOptionsRequest = {
  requestId: "<id>",
  action: "remove",
};
```

## Fields

| Field                                                                                                            | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `requestId`                                                                                                      | *string*                                                                                                         | :heavy_check_mark:                                                                                               | A Manage Passkey request id: create-verification-link with `purpose: 'passkey_manage'` (server to server).       |
| `action`                                                                                                         | [operations.RequestPasskeyManageOptionsAction](../../models/operations/request-passkey-manage-options-action.md) | :heavy_check_mark:                                                                                               | N/A                                                                                                              |
| `credentialId`                                                                                                   | *string*                                                                                                         | :heavy_minus_sign:                                                                                               | Required for `remove`: the passkey to remove, from managePasskeys.                                               |