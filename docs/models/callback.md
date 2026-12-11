# Callback

## Example Usage

```typescript
import { Callback } from "hypersender-node/models";

let value: Callback = {
  success: "https://known-barge.name",
  failed: "https://vivid-cruelty.com",
};
```

## Fields

| Field                                                                                                                        | Type                                                                                                                         | Required                                                                                                                     | Description                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `success`                                                                                                                    | *string*                                                                                                                     | :heavy_check_mark:                                                                                                           | Where the user's browser goes after a successful verification, with `phone_number` added to the query string                 |
| `failed`                                                                                                                     | *string*                                                                                                                     | :heavy_check_mark:                                                                                                           | Where the user's browser goes when verification fails, with `reason` (`already_used` or `expired`) added to the query string |