# GenerateLinkRequestMessage

## Example Usage

```typescript
import { GenerateLinkRequestMessage } from "hypersender-node/models";

let value: GenerateLinkRequestMessage = {};
```

## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `prompt`                                                         | *string*                                                         | :heavy_minus_sign:                                               | The prefilled message the user sends; the code is added after it |
| `success`                                                        | *string*                                                         | :heavy_minus_sign:                                               | Reply with the verification link; `{link}` is replaced with it   |
| `failed`                                                         | *string*                                                         | :heavy_minus_sign:                                               | N/A                                                              |
| `expired`                                                        | *string*                                                         | :heavy_minus_sign:                                               | N/A                                                              |