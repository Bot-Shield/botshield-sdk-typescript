# RequestPasskeyManageOptionsData

## Example Usage

```typescript
import { RequestPasskeyManageOptionsData } from "botshield-sdk/models/operations";

let value: RequestPasskeyManageOptionsData = {
  data: {
    options: {
      challenge: "<value>",
      rpId: "botshield.ai",
    },
  },
};
```

## Fields

| Field                                                                                                                 | Type                                                                                                                  | Required                                                                                                              | Description                                                                                                           |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `data`                                                                                                                | [operations.RequestPasskeyManageOptionsDataData](../../models/operations/request-passkey-manage-options-data-data.md) | :heavy_minus_sign:                                                                                                    | N/A                                                                                                                   |
| `error`                                                                                                               | [operations.RequestPasskeyManageOptionsError](../../models/operations/request-passkey-manage-options-error.md)        | :heavy_minus_sign:                                                                                                    | A refusal: `code` and `message`.                                                                                      |