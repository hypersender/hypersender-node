# GenerateLinkRequest

## Example Usage

```typescript
import { GenerateLinkRequest } from "hypersender-node/models";

let value: GenerateLinkRequest = {
  name: "<value>",
  message: {},
  callback: {
    success: "https://lone-cork.name",
    failed: "https://orderly-lava.net",
  },
};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `expires`                                                                       | *number*                                                                        | :heavy_minus_sign:                                                              | How long the link stays valid, in seconds (60 to 3600)                          |
| `name`                                                                          | *string*                                                                        | :heavy_check_mark:                                                              | Your app or service name, shown in the messages                                 |
| `message`                                                                       | [models.GenerateLinkRequestMessage](../models/generate-link-request-message.md) | :heavy_check_mark:                                                              | N/A                                                                             |
| `callback`                                                                      | [models.Callback](../models/callback.md)                                        | :heavy_check_mark:                                                              | N/A                                                                             |