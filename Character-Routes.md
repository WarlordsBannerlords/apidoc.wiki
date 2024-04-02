The following endpoints are related to the shop and allow you to get, buy and sell items.

- [Get account characters](#get-account-characters)
- [Get character inventory](#get-character-inventory)
- [Equip Item](#equip-item)
- [Unequip Item](#unequip-item)

## Undocumented endpoints
- [Get character](#get-character)
- [Update name](#update-name)
- [Update attributes](#update-attributes)
- [Update skills](#update-skills)
- [Update proficiencies](#update-proficiencies)
- [Update preset](#update-preset)
- [Create character](#create-character)
- [Delete character](#delete-character)

# Get account characters

> [!Warning]
> <details>
> <summary>Deprecation warning</summary>
>
> This endpoint is deprecated and will be removed in the near future, please use the other one.
> ```cli
> GET /api/v1/accounts/:id/characters
> ```
>
> | Position | Attribute | Type   | Required | Description              |
> |----------|-----------|--------|----------|--------------------------|
> | Path     | `id`      | string | Yes      | Unique id of the account |
> </details>

<details open>
<summary>Gets the list of all characters associated to an account</summary>

```cli
GET /api/v1/characters
```

## Parameters

| Position | Attribute   | Type   | Required | Description              |
|----------|-------------|--------|----------|--------------------------|
| Body     | `accountId` | string | Yes      | Unique id of the account |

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
curl --request GET \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/characters" \
--data '{ "accountId": "65cfdf83e1fe95a8455264c8" }'
```

### Example response

```json
[
  {
    "id": "65dd1a72fa45e8a7ca24d37c",
    "name": "Thyrell",
    "statistics": {
      "kills": 0,
      "deaths": 0,
      "assists": 0
    },
    "attributes": {
      "strength": 21,
      "agility": 15
    },
    "skills": {
      "ironflesh": 7,
      "power_strike": 7,
      "power_draw": 0,
      "reloading": 0,
      "shield": 0,
      "athletics": 3,
      "riding": 0,
      "training": 5
    },
    "proficiencies": {
      "one_handed": 10,
      "two_handed": 0,
      "polearms": 5,
      "archery": 0,
      "throwing": 0,
      "crossbows": 0
    },
    "inventory": {
      "head_item": "mp_visored_helmet_over_mail_coif",
      "shoulder_item": "mp_pauldron_cape_a",
      "body_item": "mp_coat_of_plates_over_mail",
      "foot_item": "mp_leather_shoes",
      "hand_item": "mp_lamellar_plate_gauntlets",
      "equipped_item1": "mp_vlandian_arming_sword",
      "equipped_item2": "mp_heavy_heater_shield",
      "equipped_item3": "mp_fast_short_bow",
      "equipped_item4": "mp_arrows_bodkin_extra",
      "mount": "mp_vlandia_horse_war",
      "harness": "mp_chain_horse_harness",
      "items": [
        "mp_visored_helmet_over_mail_coif",
        "mp_pauldron_cape_a",
        "mp_coat_of_plates_over_mail",
        "mp_leather_shoes",
        "mp_lamellar_plate_gauntlets",
        "mp_vlandian_arming_sword",
        "mp_heavy_heater_shield",
        "mp_fast_short_bow",
        "mp_arrows_bodkin_extra",
        "mp_vlandia_horse_war",
        "mp_chain_horse_harness"
      ]
    }
  },
  {
    "id": "65e1bc6bfa45e8a7ca24d381",
    "name": "Thyrell1",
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
      "body_item": "mp_burlap_sack_dress",
      "foot_item": "mp_leather_shoes",
      "equipped_item1": "mp_vlandian_sickle",
      "items": [
        "mp_burlap_sack_dress",
        "mp_leather_shoes",
        "mp_vlandian_sickle"
      ]
    }
  },
  {
    "id": "660034a135b4e86b901a2429",
    "name": "Qokujo",
    "statistics": {
      "kills": 0,
      "deaths": 0,
      "assists": 0
    },
    "attributes": {
      "strength": 24,
      "agility": 12
    },
    "skills": {
      "ironflesh": 8,
      "power_strike": 6,
      "power_draw": 0,
      "reloading": 0,
      "shield": 0,
      "athletics": 4,
      "riding": 0,
      "training": 4
    },
    "proficiencies": {
      "one_handed": 8,
      "two_handed": 0,
      "polearms": 4,
      "archery": 0,
      "throwing": 0,
      "crossbows": 0
    },
    "inventory": {
      "body_item": "mp_burlap_sack_dress",
      "foot_item": "mp_leather_shoes",
      "equipped_item1": "mp_vlandian_sickle",
      "items": [
        "mp_burlap_sack_dress",
        "mp_leather_shoes",
        "mp_vlandian_sickle"
      ]
    }
  }
]
```

## History

> - 2024-03-30: Added deprecation warning and new endpoint.
> - 2024-03-30: Documentation Added.

</details>
</details>

# Get character inventory

> [!Warning]
> <details>
> <summary>Deprecation warning</summary>
>
> This endpoint is deprecated and will be removed in the near future, please use the other one.
> ```cli
> GET /api/v1/accounts/:id/characters/:characterID/inventory
> ```
>
> | Position | Attribute     | Type   | Required | Description                |
> |----------|---------------|--------|----------|----------------------------|
> | Path     | `id`          | string | Yes      | Unique id of the account   |
> | Path     | `characterID` | string | Yes      | Unique id of the character |
> </details>

<details open>
<summary>Gets the inventory of a character</summary>

```cli
GET /api/v1/characters/inventory
```

## Parameters

| Position | Attribute     | Type   | Required | Description                |
|----------|---------------|--------|----------|----------------------------|
| Body     | `accountId`   | string | Yes      | Unique id of the account   |
| Body     | `characterId` | string | Yes      | Unique id of the character |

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
curl --request GET \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/characters/inventory" \
--data '{ "accountId": "65cfdf83e1fe95a8455264c8", "characterId": "65e1bc6bfa45e8a7ca24d381" }'
```

### Example response

```json
{
  "HeadItem": {},
  "ShoulderItem": {},
  "BodyItem": {
    "id": "mp_burlap_sack_dress",
    "name": "{=IuD9SaQM}Burlap Dress",
    "type": "BodyArmor",
    "value": 1,
    "weight": 0.5,
    "difficulty": "0",
    "ItemComponent": {
      "Armor": {
        "body_armor": 1,
        "leg_armor": 1,
        "material_type": "Cloth"
      }
    },
    "Flags": {
      "Civilian": true,
      "UseTeamColor": true
    },
    "culture": "Culture.looters"
  },
  "FootItem": {
    "id": "mp_leather_shoes",
    "name": "{=Kgnm0FkE}Leather Shoes",
    "type": "LegArmor",
    "value": 1,
    "weight": 0.7,
    "ItemComponent": {
      "Armor": {
        "leg_armor": 3,
        "covers_legs": true,
        "material_type": "Leather"
      }
    },
    "Flags": {},
    "culture": "Culture.neutral_culture"
  },
  "HandItem": {},
  "EquippedItem1": {
    "id": "mp_vlandian_sickle",
    "name": "{=4wdgiTta}Sickle",
    "type": "OneHandedSword",
    "value": 1,
    "weight": 1.1,
    "Flags": {},
    "culture": "Culture.neutral_culture",
    "swing_damage": 51,
    "swing_speed": 97,
    "thrust_speed": 93
  },
  "EquippedItem2": {},
  "EquippedItem3": {},
  "EquippedItem4": {},
  "EquippedItem5": {},
  "Mount": {},
  "Harness": {},
  "Items": [
    {
      "id": "mp_burlap_sack_dress",
      "name": "{=IuD9SaQM}Burlap Dress",
      "type": "BodyArmor",
      "value": 1,
      "weight": 0.5,
      "difficulty": "0",
      "ItemComponent": {
        "Armor": {
          "body_armor": 1,
          "leg_armor": 1,
          "material_type": "Cloth"
        }
      },
      "Flags": {
        "Civilian": true,
        "UseTeamColor": true
      },
      "culture": "Culture.looters"
    },
    {
      "id": "mp_leather_shoes",
      "name": "{=Kgnm0FkE}Leather Shoes",
      "type": "LegArmor",
      "value": 1,
      "weight": 0.7,
      "ItemComponent": {
        "Armor": {
          "leg_armor": 3,
          "covers_legs": true,
          "material_type": "Leather"
        }
      },
      "Flags": {},
      "culture": "Culture.neutral_culture"
    },
    {
      "id": "mp_vlandian_sickle",
      "name": "{=4wdgiTta}Sickle",
      "type": "OneHandedSword",
      "value": 1,
      "weight": 1.1,
      "Flags": {},
      "culture": "Culture.neutral_culture",
      "swing_damage": 51,
      "swing_speed": 97,
      "thrust_speed": 93
    }
  ]
}
```

## History

> - 2024-04-01: Added deprecation warning and new endpoint.
> - 2024-04-01: Documentation Added.

</details>
</details>

# Equip Item

<details open>
<summary>Equips an item to the character's inventory</summary>

```cli
GET /api/v1/characters/equip
```

## Parameters

| Position | Attribute     | Type   | Required | Description                    |
|----------|---------------|--------|----------|--------------------------------|
| Body     | `accountId`   | string | Yes      | Unique id of the account       |
| Body     | `characterId` | string | Yes      | Unique id of the character     |
| Body     | `itemId`      | string | Yes      | Unique id of the item to equip |

## Response codes

- `200: OK` if successful.
- `400: Bad request` if body sent is invalid.
- `400: Bad request` if body characterId doesn't exist on account.
- `400: Bad request` if itemId doesn't exist.
- `401: Unauthorized` if token authorization doesn't fit request.
- `500: Internal Server Error` if request fails.

<details>
<summary>More details</summary>

## Examples

### Example requests

```shell
curl --request GET \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/characters/equip" \
--data '{ "accountId":    "65cfdf83e1fe95a8455264c8",
          "characterId":  "65dd1a72fa45e8a7ca24d37c",
          "itemId":       "mp_hatchet_axe" \
        }'
```

### Example response

```json
{
  "id": "65dd1a72fa45e8a7ca24d37c",
  "name": "Thyrell",
  "statistics": {
    "kills": 0,
    "deaths": 0,
    "assists": 0
  },
  "attributes": {
    "strength": 21,
    "agility": 15
  },
  "skills": {
    "ironflesh": 7,
    "power_strike": 7,
    "power_draw": 0,
    "reloading": 0,
    "shield": 0,
    "athletics": 3,
    "riding": 0,
    "training": 5
  },
  "proficiencies": {
    "one_handed": 10,
    "two_handed": 0,
    "polearms": 5,
    "archery": 0,
    "throwing": 0,
    "crossbows": 0
  },
  "inventory": {
    "head_item": "mp_visored_helmet_over_mail_coif",
    "shoulder_item": "mp_pauldron_cape_a",
    "body_item": "mp_imperial_mail_vest",
    "foot_item": "mp_leather_shoes",
    "hand_item": "mp_lamellar_plate_gauntlets",
    "equipped_item1": "mp_vlandian_arming_sword",
    "equipped_item2": "mp_heavy_heater_shield",
    "equipped_item3": "mp_fast_short_bow",
    "equipped_item5": "mp_hatchet_axe",
    "mount": "mp_vlandia_horse_war",
    "harness": "mp_chain_horse_harness",
    "items": [
      "mp_visored_helmet_over_mail_coif",
      "mp_pauldron_cape_a",
      "mp_coat_of_plates_over_mail",
      "mp_leather_shoes",
      "mp_lamellar_plate_gauntlets",
      "mp_vlandian_arming_sword",
      "mp_heavy_heater_shield",
      "mp_fast_short_bow",
      "mp_arrows_bodkin_extra",
      "mp_vlandia_horse_war",
      "mp_chain_horse_harness",
      "mp_hatchet_axe",
      "mp_pointed_skullcap_over_cloth_headwrap",
      "mp_brass_scale_shoulders",
      "mp_imperial_mail_vest",
      "mp_strapped_leather_bracers",
      "mp_empire_horseman_boots"
    ]
  }
}
```

## History

> - 2024-04-03: Endpoint and documentation added.

</details>
</details>

# Unequip Item

<details open>
<summary>Unequips an item from the character's inventory</summary>

```cli
GET /api/v1/characters/unequip
```

## Parameters

| Position | Attribute     | Type   | Required | Description                      |
|----------|---------------|--------|----------|----------------------------------|
| Body     | `accountId`   | string | Yes      | Unique id of the account         |
| Body     | `characterId` | string | Yes      | Unique id of the character       |
| Body     | `itemId`      | string | Yes      | Unique id of the item to unequip |

## Response codes

- `200: OK` if successful.
- `400: Bad request` if body sent is invalid.
- `400: Bad request` if body characterId doesn't exist on account.
- `400: Bad request` if itemId doesn't exist.
- `401: Unauthorized` if token authorization doesn't fit request.
- `500: Internal Server Error` if request fails.

<details>
<summary>More details</summary>

## Examples

### Example requests

```shell
curl --request GET \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/characters/unequip" \
--data '{ "accountId":    "65cfdf83e1fe95a8455264c8",
          "characterId":  "65dd1a72fa45e8a7ca24d37c",
          "itemId":       "mp_hatchet_axe" \
        }'
```

### Example response

```json
{
  "id": "65dd1a72fa45e8a7ca24d37c",
  "name": "Thyrell",
  "statistics": {
    "kills": 0,
    "deaths": 0,
    "assists": 0
  },
  "attributes": {
    "strength": 21,
    "agility": 15
  },
  "skills": {
    "ironflesh": 7,
    "power_strike": 7,
    "power_draw": 0,
    "reloading": 0,
    "shield": 0,
    "athletics": 3,
    "riding": 0,
    "training": 5
  },
  "proficiencies": {
    "one_handed": 10,
    "two_handed": 0,
    "polearms": 5,
    "archery": 0,
    "throwing": 0,
    "crossbows": 0
  },
  "inventory": {
    "head_item": "mp_visored_helmet_over_mail_coif",
    "shoulder_item": "mp_pauldron_cape_a",
    "body_item": "mp_imperial_mail_vest",
    "foot_item": "mp_leather_shoes",
    "hand_item": "mp_lamellar_plate_gauntlets",
    "equipped_item1": "mp_vlandian_arming_sword",
    "equipped_item2": "mp_heavy_heater_shield",
    "equipped_item3": "mp_fast_short_bow",
    "mount": "mp_vlandia_horse_war",
    "harness": "mp_chain_horse_harness",
    "items": [
      "mp_visored_helmet_over_mail_coif",
      "mp_pauldron_cape_a",
      "mp_coat_of_plates_over_mail",
      "mp_leather_shoes",
      "mp_lamellar_plate_gauntlets",
      "mp_vlandian_arming_sword",
      "mp_heavy_heater_shield",
      "mp_fast_short_bow",
      "mp_arrows_bodkin_extra",
      "mp_vlandia_horse_war",
      "mp_chain_horse_harness",
      "mp_hatchet_axe",
      "mp_pointed_skullcap_over_cloth_headwrap",
      "mp_brass_scale_shoulders",
      "mp_imperial_mail_vest",
      "mp_strapped_leather_bracers",
      "mp_empire_horseman_boots"
    ]
  }
}
```

## History

> - 2024-04-03: Endpoint and documentation added.

</details>
</details>