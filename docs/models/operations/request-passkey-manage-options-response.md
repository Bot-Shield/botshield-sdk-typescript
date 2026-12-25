# RequestPasskeyManageOptionsResponse

The challenge at `data.data`, or a refusal at `data.error`.

## Example Usage

```typescript
import { RequestPasskeyManageOptionsResponse } from "botshield-sdk/models/operations";

let value: RequestPasskeyManageOptionsResponse = {
  data: {
    data: {
      options: {
        challenge: "<value>",
        rpId: "botshield.ai",
      },
    },
  },
};
```

## Fields

| Field                                                                                                        | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `data`                                                                                                       | [operations.RequestPasskeyManageOptionsData](../../models/operations/request-passkey-manage-options-data.md) | :heavy_check_mark:                                                                                           | N/A                                                                                                          |