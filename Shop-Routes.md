The following endpoints are related to the shop and allow you to get, buy and sell items.

- [Get shop items](#get-shop-items)
- [Get shop item by id](#get-shop-item-by-id)
- [Buy item](#buy-item)
- [Sell item](#sell-item)

# Get shop items

<details open>
<summary>Gets the shop items based on an optionally passed filter.</summary>

```cli
GET /api/v1/shop
```

## Parameters

| Position | Attribute  | Type   | Required | Default              | Description                                                |
|----------|------------|--------|----------|----------------------|------------------------------------------------------------|
| Body     | `filter`   | Object | No       | { }                  | Object mapping the desired filters (See [Filter](#filter)) |
| Body     | `page`     | Number | No       | 1, if `pageSize` set | Which page of `pageSize` is returned.                      |
| Body     | `pageSize` | Number | No       | 100, if `page` set   | Amount of items per page.                                  |
| Body     | `sort`     | Object | No       |                      | Object mapping the desired sorting (See [Sort](#sort))     |

<details open>
<summary>Filter & Sort</summary>

### Filter

Here is the list of accepted filters, their type and parameter name.  
They can all be combined, independent of order.

| Parameter name  | Type   | Description                            |
|-----------------|--------|----------------------------------------|
| `name`          | String | The item name                          |
| `type`          | String | The item type (e.g. HeadArmor)         |
| `subType`       | String | The item subtype (e.g. two_handed_wpn) |
| `value`         | Number | The item's gold value                  |
| `difficulty`    | String | TBD: currently unused                  |
| `culture`       | String | The item's culture origin              |
| `swingDamage`   | Number | Melee weapon swing damage              |
| `thrustDamage`  | Number | Melee weapon thrust damage             |
| `missileDamage` | Number | Ranged weapon missile damage           |
| `swingSpeed`    | Number | Melee weapon swing speed               |
| `thrustSpeed`   | Number | Melee weapon thrust speed              |
| `missileSpeed`  | Number | Ranged weapon missile speed            |

### Sort

Here is the list of accepted fields for sorting.  
Order is independent.  
Use 1 for ascending order and -1 for descending order.

| Parameter name  | Description                            |
|-----------------|----------------------------------------|
| `name`          | The item name                          |
| `type`          | The item type (e.g. HeadArmor)         |
| `subType`       | The item subtype (e.g. two_handed_wpn) |
| `value`         | The item's gold value                  |
| `weight`        | The item's weight                      |
| `difficulty`    | TBD: currently unused                  |
| `culture`       | The item's culture origin              |
| `swingDamage`   | Melee weapon swing damage              |
| `thrustDamage`  | Melee weapon thrust damage             |
| `missileDamage` | Ranged weapon missile damage           |
| `swingSpeed`    | Melee weapon swing speed               |
| `thrustSpeed`   | Melee weapon thrust speed              |
| `missileSpeed`  | Ranged weapon missile speed            |

</details>

## Response codes

- `200: OK` if successful.
- `400: Bad Request` if the request body was invalid.
- `500: Internal Server Error` if an issue occurred during the querying process.

<details>
<summary>More details</summary>

## Examples

### Example requests

- Get all shop items

```shell
curl --request GET \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/shop"
```

- Get the second page of all items, with max 25 items per page.

```shell
curl --request GET \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/shop" \
--data '{"page": 2,"pageSize":25}'
```

- Gets all items with type 'HeadArmor'

```shell
curl --request GET \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/shop" \
--data '{"filter": {"type": "HeadArmor"}}'
```

- Gets the first 100 heaviest items with subtype 'body_armor', sorted by descending weight

```shell
curl --request GET \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/shop" \
--data '{
          "filter": {"subtype": "body_armor"},
          "page": 1,
          "sort": {"weight": -1}
        }'
```

- Sorts the items in alphabetical name order and returns the first 50.

```shell
curl --request GET \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/shop" \
--data '{
          "pageSize":50,
          "sort": {"name": 1}
        }'
```

### Example response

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

## History

> - 2024-04-05: New available filtering parameters added.
> - 2024-04-05: Added sorting functionality.
> - 2024-03-28: `page` now defaults to 1 if pageSize is set alone.
> - 2024-03-23: Documentation Added.
</details>
</details>

# Get shop item by id

<details open>
<summary>Gets an item, using its unique string identifier</summary>

```cli
GET /api/v1/shop/:item-id
```

## Parameters

| Position | Attribute | Type   | Required | Description           |
|----------|-----------|--------|----------|-----------------------|
| Path     | `item-id` | string | Yes      | Unique id of the item |

## Response codes

- `200: OK` if successful.
- `500: Internal Server Error` if query fails.

<details>
<summary>More details</summary>

## Examples

### Example requests

```shell
curl --request GET \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/shop/mp_mail_shoulders"
```

### Example response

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

## History

> - 2024-03-23: Documentation Added.
</details>
</details>

# Buy item

<details open>
<summary>Buys an item for an account's active character, lowering the account's balance by the item's value.</summary>

```cli
POST /api/v1/shop/buy
```

## Parameters

| Position | Attribute    | Type   | Required | Description                  |
|----------|--------------|--------|----------|------------------------------|
| Body     | `userId`     | string | Yes      | Unique id of the account     |
| Body     | `targetItem` | string | Yes      | Unique id of the item to buy |

## Response codes

- `200: OK` if successful.
- `400: Bad request` if body sent is invalid.
- `401: Unauthorized` if token authorization doesn't fit request.
- `500: Internal Server Error` if query fails.

<details>
<summary>More details</summary>

## Examples

### Example requests

```shell
curl --request POST \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/shop/buy" \
--data '{"userId":"65d3ee5e9818b2ed9496d499","targetItem":"mp_desert_helmet"}'
```

### Example response

```json
{
  "id": "65d3ee5e9818b2ed9496d499",
  "key": "76561198068182639",
  "name": "aethelwulf",
  "platform": "steam",
  "avatar": "https://avatars.steamstatic.com/047c6384f877217d23ff66a7515d6631786e388e.jpg",
  "balance": 4997,
  "activeCharacter": "65d3ee679818b2ed9496d49a",
  "role": "user",
  "characters": [
    {
      "id": "65d3ee679818b2ed9496d49a",
      "name": "aethel",
      "statistics": {
        "kills": 0,
        "deaths": 0,
        "assists": 0
      },
      "attributes": {
        "strength": 0,
        "agility": 0
      },
      "skills": {
        "ironflesh": 0,
        "power_strike": 0,
        "power_draw": 0,
        "reloading": 0,
        "shield": 0,
        "athletics": 0,
        "riding": 0,
        "training": 0
      },
      "proficiencies": {
        "one_handed": 0,
        "two_handed": 0,
        "polearms": 0,
        "archery": 0,
        "throwing": 0,
        "crossbows": 0
      },
      "inventory": {
        "head_item": "mp_pointed_skullcap_over_cloth_headwrap",
        "shoulder_item": "default_shoulder",
        "body_item": "default_body",
        "foot_item": "default_foot",
        "hand_item": "default_hand",
        "equipped_item1": "mp_battanian_throwing_axe",
        "equipped_item2": "mp_battanian_throwing_axe",
        "equipped_item3": "mp_battanian_throwing_axe",
        "equipped_item4": "default_equipped4",
        "equipped_item5": "default_equipped5",
        "items": [
          "default_item1",
          "default_item2",
          "default_item3",
          "mp_desert_helmet"
        ]
      }
    },
    {
      "id": "65db284efa45e8a7ca24d378",
      "name": "kewp",
      "statistics": {
        "kills": 0,
        "deaths": 0,
        "assists": 0
      },
      "attributes": {
        "strength": 6,
        "agility": 6
      },
      "skills": {
        "ironflesh": 0,
        "power_strike": 0,
        "power_draw": 0,
        "reloading": 0,
        "shield": 0,
        "athletics": 0,
        "riding": 0,
        "training": 0
      },
      "proficiencies": {
        "one_handed": 0,
        "two_handed": 0,
        "polearms": 0,
        "archery": 0,
        "throwing": 0,
        "crossbows": 0
      },
      "inventory": {
        "head_item": "default_head",
        "shoulder_item": "default_shoulder",
        "body_item": "default_body",
        "foot_item": "default_foot",
        "hand_item": "default_hand",
        "equipped_item1": "default_equipped1",
        "equipped_item2": "default_equipped2",
        "equipped_item3": "default_equipped3",
        "equipped_item4": "default_equipped4",
        "equipped_item5": "default_equipped5"
      }
    }
  ]
}
```

## History

> - 2024-03-23: Modified target item input to `targetItem` from `target-item`.
> - 2024-03-23: Documentation Added.
</details>
</details>

# Sell item

<details open>
<summary>Sell an item for an account's active character, increasing the account's balance by half item's value (floored), up to the maximum allowed amount.</summary>

```cli
POST /api/v1/shop/sell
```

## Parameters

| Position | Attribute    | Type   | Required | Description                   |
|----------|--------------|--------|----------|-------------------------------|
| Body     | `userId`     | string | Yes      | Unique id of the account      |
| Body     | `targetItem` | string | Yes      | Unique id of the item to sell |

## Response codes

- `200: OK` if successful.
- `400: Bad request` if body sent is invalid.
- `401: Unauthorized` if token authorization doesn't fit request.
- `500: Internal Server Error` if query fails.

<details>
<summary>More details</summary>

## Examples

### Example requests

```shell
curl --request POST \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/shop/sell" \
--data '{"userId":"65d3ee5e9818b2ed9496d499","targetItem":"mp_desert_helmet"}'
```

### Example response

```json
{
  "id": "65d3ee5e9818b2ed9496d499",
  "key": "76561198068182639",
  "name": "aethelwulf",
  "platform": "steam",
  "avatar": "https://avatars.steamstatic.com/047c6384f877217d23ff66a7515d6631786e388e.jpg",
  "balance": 4998,
  "activeCharacter": "65d3ee679818b2ed9496d49a",
  "role": "user",
  "characters": [
    {
      "id": "65d3ee679818b2ed9496d49a",
      "name": "aethel",
      "statistics": {
        "kills": 0,
        "deaths": 0,
        "assists": 0
      },
      "attributes": {
        "strength": 0,
        "agility": 0
      },
      "skills": {
        "ironflesh": 0,
        "power_strike": 0,
        "power_draw": 0,
        "reloading": 0,
        "shield": 0,
        "athletics": 0,
        "riding": 0,
        "training": 0
      },
      "proficiencies": {
        "one_handed": 0,
        "two_handed": 0,
        "polearms": 0,
        "archery": 0,
        "throwing": 0,
        "crossbows": 0
      },
      "inventory": {
        "head_item": "mp_pointed_skullcap_over_cloth_headwrap",
        "shoulder_item": "default_shoulder",
        "body_item": "default_body",
        "foot_item": "default_foot",
        "hand_item": "default_hand",
        "equipped_item1": "mp_battanian_throwing_axe",
        "equipped_item2": "mp_battanian_throwing_axe",
        "equipped_item3": "mp_battanian_throwing_axe",
        "equipped_item4": "default_equipped4",
        "equipped_item5": "default_equipped5",
        "items": [
          "default_item1",
          "default_item2",
          "default_item3"
        ]
      }
    },
    {
      "id": "65db284efa45e8a7ca24d378",
      "name": "kewp",
      "statistics": {
        "kills": 0,
        "deaths": 0,
        "assists": 0
      },
      "attributes": {
        "strength": 6,
        "agility": 6
      },
      "skills": {
        "ironflesh": 0,
        "power_strike": 0,
        "power_draw": 0,
        "reloading": 0,
        "shield": 0,
        "athletics": 0,
        "riding": 0,
        "training": 0
      },
      "proficiencies": {
        "one_handed": 0,
        "two_handed": 0,
        "polearms": 0,
        "archery": 0,
        "throwing": 0,
        "crossbows": 0
      },
      "inventory": {
        "head_item": "default_head",
        "shoulder_item": "default_shoulder",
        "body_item": "default_body",
        "foot_item": "default_foot",
        "hand_item": "default_hand",
        "equipped_item1": "default_equipped1",
        "equipped_item2": "default_equipped2",
        "equipped_item3": "default_equipped3",
        "equipped_item4": "default_equipped4",
        "equipped_item5": "default_equipped5"
      }
    }
  ]
}
```

## History

> - 2024-03-23: Modified target item input to `targetItem` from `target-item`.
> - 2024-03-23: Documentation Added.

</details>
</details>