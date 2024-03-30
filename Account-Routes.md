The following endpoints are related to accounts and will generally require the account's id (database unique id) or the
account's key (steam/epic/xbox key).

- [Get accounts](#get-accounts)
- [Get account by ID](#get-account-by-id)
- [Get account by Key](#get-account-by-key)
- [Get active character](#get-active-character)
- [Set active character](#set-active-character)
- [Get active character value](#get-active-character-value)
- [Get account clan](#get-account-clan)


# Get accounts
<details open>
<summary>Gets all the accounts stored in the database.</summary>

```plaintext
GET /api/v1/accounts
```

## Response codes
- `200: OK` if successful.
- `400: Bad Request` if query fails.

<details>
<summary>More details</summary>

## Examples
### Example request
```shell
curl --header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/accounts"
```

### Example response
```json
[
  {
    "id": "123abc456def",
    "key": "987654321",
    "name": "AccountName",
    "platform": "steam",
    "avatar": "https://avatars.steamstatic.com/8f9s6d9v89f6s9.jpg",
    "balance": 1337,
    "activeCharacter": "9s7f5f98s7fg5s8",
    "role": "user",
    "characters": [
      {
        "id": "9s7f5f98s7fg5s8",
        "name": "CharacterName",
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
]
```

## History
> - 2024-03-10: Documentation Added.
</details>
</details>

# Get account by id
<details open>
<summary>Gets an account from the database by its unique id.</summary>

```plaintext
GET /api/v1/accounts/:id
```

## Parameters
| Position | Attribute | Type   | Required | Description              |
|----------|-----------|--------|----------|--------------------------|
| Path     | `id`      | string | Yes      | Unique id of the account |

## Response codes
- `200: OK` if successful.
- `400: Bad Request` if query fails.

<details>
<summary>More details</summary>

## Examples
### Example request
```shell
curl --header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/accounts/<accountId>"
```

### Example response
```json
{
  "id": "123abc456def",
  "key": "987654321",
  "name": "AccountName",
  "platform": "steam",
  "avatar": "https://avatars.steamstatic.com/8f9s6d9v89f6s9.jpg",
  "balance": 1337,
  "activeCharacter": "9s7f5f98s7fg5s8",
  "role": "user",
  "characters": [
    {
      "id": "9s7f5f98s7fg5s8",
      "name": "CharacterName",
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
> - 2024-03-10: Documentation Added.
</details>
</details>

# Get account by key
<details open>
<summary>Gets an account from the database by its platform key.</summary>

```plaintext
GET /api/v1/accounts/key/:key
```

## Parameters
| Position | Attribute | Type   | Required | Description                 |
|----------|-----------|--------|----------|-----------------------------|
| Path     | `key`     | string | Yes      | Platform key of the account |

## Response codes
- `200: OK` if successful.
- `400: Bad Request` if query fails.

<details>
<summary>More details</summary>

## Examples
### Example request
```shell
curl --header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/accounts/key/<accountKey>"
```

### Example response
```json
{
  "id": "123abc456def",
  "key": "987654321",
  "name": "AccountName",
  "platform": "steam",
  "avatar": "https://avatars.steamstatic.com/8f9s6d9v89f6s9.jpg",
  "balance": 1337,
  "activeCharacter": "9s7f5f98s7fg5s8",
  "role": "user",
  "characters": [
    {
      "id": "9s7f5f98s7fg5s8",
      "name": "CharacterName",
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
> - 2024-03-10: Documentation Added.
</details>
</details>

# Get active character
<details open>
<summary>Gets an account's active character, using the account's unique id.</summary>

```plaintext
GET /api/v1/accounts/:id/characters/active
```

## Parameters
| Position | Attribute | Type   | Required | Description              |
|----------|-----------|--------|----------|--------------------------|
| Path     | `id`      | string | Yes      | Unique id of the account |

## Response codes
- `200: OK` if successful.
- `400: Bad Request` if query fails.

<details>
<summary>More details</summary>

## Examples
### Example request
```shell
curl --header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/accounts/<accountId>/characters/active"
```

### Example response
```json
{
  "id": "9s7f5f98s7fg5s8",
  "name": "CharacterName",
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
```

## History
> - 2024-03-10: Documentation Added.
</details>
</details>

# Set active character
<details open>
<summary>Sets an account's active character, using the account and character unique ids.
If successful, the account's active character is returned.</summary>

```plaintext
PUT /api/v1/accounts/:id/characters/active
```

## Parameters
| Position | Attribute     | Type   | Required | Description                           |
|----------|---------------|--------|----------|---------------------------------------|
| Path     | `id`          | string | Yes      | Unique id of the account              |
| Body     | `characterId` | string | Yes      | Unique id of the new active character |

## Response codes
- `200: OK` if successful.
- `400: Bad Request` if request fails.

<details>
<summary>More details</summary>

## Examples
### Example request
```shell
curl --request PUT \
--header "Authorization: Bearer <JWT Token>" \
--header "Content-Type: application/json" \
--url "http://<HOST>:<PORT>/api/v1/accounts/<AccountId>/characters/active" \
--data '{ "characterId":"<characterId>" }'
```

### Example response
```json
{
  "id": "9s7f5f98s7fg5s8",
  "name": "CharacterName",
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
```

## History
> - 2024-03-10: Documentation Added.
</details>
</details>

# Get active character value
<details open>
<summary>Gets the total value of an account's active character equipped items.</summary>

```plaintext
GET /api/v1/accounts/:id/characters/active/value
```

## Parameters
| Position | Attribute | Type   | Required | Description              |
|----------|-----------|--------|----------|--------------------------|
| Path     | `id`      | string | Yes      | Unique id of the account |

## Response codes
- `200: OK` if successful.
- `400: Bad Request` if query of the account fails.
- `500: Internal Server Error` if an issue occurred while querying items.

<details>
<summary>More details</summary>

## Examples
### Example request
```shell
curl --header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/accounts/65cfdf83e1fe95a8455264c8/characters/active/value"
```

### Example response
```json
340
```

## History
> - 2024-03-23: Documentation and API added.
</details>
</details>

# Get account clan
<details open>
<summary>Gets the clan associated with an account.</summary>

```plaintext
GET /api/v1/accounts/:id/clan
```

## Parameters
| Position | Attribute | Type   | Required | Description              |
|----------|-----------|--------|----------|--------------------------|
| Path     | `id`      | string | Yes      | Unique id of the account |


## Response codes
- `200: OK` if successful.
- `400: Bad Request` if query fails.

<details>
<summary>More details</summary>

## Examples
### Example request
```shell
curl --request GET \
--header "Authorization: Bearer <JWT Token>" \
--url "http://<HOST>:<PORT>/api/v1/accounts/<AccountId>/clan"
```

### Example response
```json
{
  "id": "65dc6c825c6e764",
  "settings": {
    "taxRate": 0,
    "region": "Global",
    "joinType": "Open",
    "name": "drake",
    "tag": "DRK",
    "description": "New Clan Description",
    "bannerString": "New Clan Banner",
    "colors": {
      "primaryColor": "#000000",
      "secondaryColor": "#000000"
    }
  },
  "leaderId": "65d3ee5e9818b2ed9496d499",
  "coLeaderIds": [
    "65cfdfafe1fe95a8455264ca"
  ],
  "memberIds": [
    "65d3ee5e9818b2ed9496d499",
    "65cfdf83e1fe95a8455264c8"
  ],
  "requestIds": [],
  "treasury": 201,
  "famePoints": 0
}
```

## History
> - 2024-03-10: Documentation Added.
</details>
</details>
