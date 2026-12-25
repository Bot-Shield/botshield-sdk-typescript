# Purpose

`passkey_manage` asks for a Manage Passkey request: the request your app then uses with inlinePasskey.manageOptions, .managePasskeys and .removePasskey so the person can see and remove their BotShield passkeys inside your app. Secret key only (a site key is refused), with `partner_user_ref`, never with `notarize` or `act`. The request is never completed; it expires. Absent: a normal request.

## Example Usage

```typescript
import { Purpose } from "botshield-sdk/models/operations";

let value: Purpose = "passkey_manage";
```

## Values

```typescript
"passkey_manage"
```