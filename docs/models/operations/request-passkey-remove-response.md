# RequestPasskeyRemoveResponse

`removed: true` at `data.data`, or a refusal at `data.error`.

## Example Usage

```typescript
import { RequestPasskeyRemoveResponse } from "botshield-sdk/models/operations";

let value: RequestPasskeyRemoveResponse = {
  data: {},
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `data`                                                                                        | [operations.RequestPasskeyRemoveData](../../models/operations/request-passkey-remove-data.md) | :heavy_check_mark:                                                                            | N/A                                                                                           |