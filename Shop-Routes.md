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
--url "http://<HOST>:<PORT>/api/v1/shop" \
--data '{"filter":{"type":"HeadArmor"},"page": 1,"pageSize":1}'
```

- Get the second page of all items, with max 25 items per page.
```shell
curl --request GET \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/shop" \
--data '{"page": 2,"pageSize":25}'
```

- Gets all items with type 'head armor'
```shell
curl --request GET \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/shop" \
--data '{"filter": {"type": "HeadArmor"}}'
```

- Gets the first 100 items with subtype body_armor
```shell
curl --request GET \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/shop" \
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

# Buy item
<details open>
<summary>Buys an item for an account's active character, lowering the account's balance by the item's value.</summary>

```cli
POST /api/v1/shop/buy
```

## Example requests
```shell
curl --request POST \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/shop/buy" \
--data '{"userId":"65d3ee5e9818b2ed9496d499","targetItem":"mp_desert_helmet"}'
```

## Example response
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

## Response codes
- `200: OK` if successful.
- `400: Bad request` if body sent is invalid.
- `401: Unauthorized` if token authorization doesn't fit request.
- `500: Internal Server Error` if query fails.

## History
> - 2024-03-23: Modified target item input to `targetItem` from `target-item`.
> - 2024-03-23: Documentation Added.

</details>

# Sell item
<details open>
<summary>Sell an item for an account's active character, increasing the account's balance by half item's value (floored), up to the maximum allowed amount.</summary>

```cli
POST /api/v1/shop/sell
```

## Example requests
```shell
curl --request POST \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/shop/sell" \
--data '{"userId":"65d3ee5e9818b2ed9496d499","targetItem":"mp_desert_helmet"}'
```

## Example response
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
          "default_item3",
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

## Response codes
- `200: OK` if successful.
- `400: Bad request` if body sent is invalid.
- `401: Unauthorized` if token authorization doesn't fit request.
- `500: Internal Server Error` if query fails.

## History
> - 2024-03-23: Modified target item input to `targetItem` from `target-item`.
> - 2024-03-23: Documentation Added.

</details>

# Page History
> - 2024-03-22: Documentation Added.