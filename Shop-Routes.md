The following endpoints are related to the shop and allow you to get, buy and sell items.

- [Get shop items](#get-shop-items)
- [Get shop item by id](#get-shop-item-by-id)

# Get shop items
<details open>
<summary>Gets the shop items based on an optionally passed filter.</summary>

```cli
GET /api/v1/shop
```

The endpoint also support optional pagination.  
The currently supported filters are:
- type
- subtype


## Example requests
- Get all shop items
```shell
curl --request GET \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://212.125.27.119:1323/api/v1/shop" \
--data '{"filter":{"type":"HeadArmor"},"page": 1,"pageSize":1}'
```

- Get the second page of all items, with max 25 items per page.
```shell
curl --request GET \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://212.125.27.119:1323/api/v1/shop" \
--data '{"page": 2,"pageSize":25}'
```

- Gets all items with type 'head armor'
```shell
curl --request GET \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://212.125.27.119:1323/api/v1/shop" \
--data '{"filter": {"type": "HeadArmor"}}'
```

- Gets the first 100 items with subtype body_armor
```shell
curl --request GET \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://212.125.27.119:1323/api/v1/shop" \
--data '{"filter": {"subtype": "body_armor"}, "page": 1}'
```

## Example response
```json
[
  {
    "id": "mp_pointed_skullcap_over_cloth_headwrap",
    "name": "{=LqA9uBH9}Pointed Skullcap over Cloth Headwrap",
    "type": "HeadArmor",
    "subtype": "head_armor",
    "value": 1,
    "weight": 1.1,
    "difficulty": "0",
    "ItemComponent": {
      "Armor": {
        "head_armor": 16,
        "material_type": "Plate"
      }
    },
    "Flags": {
      "UseTeamColor": true
    },
    "culture": "Culture.aserai"
  },
  {
    "id": "mp_aserai_civil_c_head",
    "name": "{=ZFETxZKP}Keffiyeh with Silken Band",
    "type": "HeadArmor",
    "value": 1,
    "weight": 0.1,
    "ItemComponent": {
      "Armor": {
        "head_armor": 2,
        "material_type": "Cloth"
      }
    },
    "Flags": {
      "Civilian": true,
      "UseTeamColor": true
    },
    "culture": "Culture.aserai"
  }
]
```

## Response codes
- `200: OK` if successful.
- `400: Bad Request` if the request body was invalid.
- `500: Internal Server Error` if an issue occurred during the querying process.

## History
> - 2024-03-23: Documentation Added.

</details>

# Get shop item by id
<details open>
<summary>Gets an item, using its unique string identifier</summary>

```cli
GET /api/v1/shop/:item-id
```

## Example requests
```shell
curl --request GET \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/shop/mp_mail_shoulders"
```

## Example response
```json
{
  "id": "mp_mail_shoulders",
  "name": "{=JkLoAelJ}Mail Shoulders",
  "type": "Cape",
  "subtype": "body_armor",
  "value": 1,
  "weight": 2.7,
  "difficulty": "0",
  "ItemComponent": {
    "Armor": {
      "body_armor": 11,
      "material_type": "Chainmail"
    }
  },
  "Flags": {
    "UseTeamColor": true
  },
  "culture": "Culture.sturgia"
}
```

## Response codes
- `200: OK` if successful.
- `500: Internal Server Error` if query fails.

## History
> - 2024-03-23: Documentation Added.

</details>

# Page History
> - 2024-03-22: Documentation Added.