# SecuredAccountsNumberCheckResultStatus

`checked`: the member confirmed with their passkey in the BotShield app, signed in as the BotShield ID linked to them, and it has a verified number (checked against the number on their BotShield). `not_checked`: they answered, but it could not be checked. `pending`: not answered yet. `expired`: not answered within five minutes.

## Example Usage

```typescript
import { SecuredAccountsNumberCheckResultStatus } from "botshield-sdk/models/operations";

let value: SecuredAccountsNumberCheckResultStatus = "not_checked";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"pending" | "checked" | "not_checked" | "expired" | Unrecognized<string>
```