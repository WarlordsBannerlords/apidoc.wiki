The following endpoints are for bulk changes, used by the game server and/or admins.

# Increment accounts' balance

> [!Warning]
> <details>
> <summary>Deprecation warning</summary>
>
> This endpoint is deprecated and will be removed in the near future, please use the other one.
> ```cli
> PUT /bulk/balance
> ```
>
> | Position  | Attribute | Type   | Required | Description                             |
> |-----------|-----------|--------|----------|-----------------------------------------|
> | Body      |           | Array  | Yes      | List of individual updates              |
> | In array  |           | Object | Yes      | Individual update                       |
> | In object | `key`     | String | Yes      | Account key                             |
> | In object | `balance` | Number | Yes      | Value to increment account balance with |
> </details>

<details open>
<summary>Increment a list of accounts' balance by a specified value</summary>

```cli
POST /api/v1/bulk/balance
```

## Parameters

> | Position  | Attribute | Type   | Required | Description                             |
> |-----------|-----------|--------|----------|-----------------------------------------|
> | Body      |           | Array  | Yes      | List of individual updates              |
> | In array  |           | Object | Yes      | Individual update                       |
> | In object | `key`     | String | Yes      | Account key                             |
> | In object | `balance` | Number | Yes      | Value to increment account balance with |

## Response codes

- `200: OK` if successful.
- `400: Bad request` if body sent is invalid.
- `401: Unauthorized` if token authorization doesn't fit request.
- `500: Internal Server Error` if update fails.

<details>
<summary>More details</summary>

## Examples

### Example requests

```shell
curl --request POST \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/bulk/increment-balance" \
--data '[{ "key":"76561198375168995","balance":1 },{"key":"76561198038039619","balance":12}]'
```

### Example response

```json
{}
```

## History

> - 2024-04-01: Added deprecation warning and new endpoint.
> - 2024-04-01: Documentation Added.

</details>
</details>