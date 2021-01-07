# REST Schnittstelle

| REST | |
| - | - |
| Basis Pfad | `/api` |
| Verwendung | Die REST-Schnittstelle wird für Interaktionen verwendet, die durch einen nicht angemeldeten Benutzer ausgeführt werden |

## Endpunkte

### Name setzen / registrieren (`/name`)

| Endpunkt | Name setzen / registrieren (`/name`) |
| - | - |
| Pfad | `/name` |
| HTTP-Methode | POST |
| Request Body Type | `application/json` |
| Request Body Beispiel | `"Luca"` |
| Request Body Beschreibung | Name |
| Response Body Type | `application/json` |
| Response Body Beschreibung | user-id:secret |
| Response Body Beispiel | `"67a182bc-1517-4833-ac01-091d8b002548:5ef34d8c-e12e-4bd3-8d61-81556ef35652"` |

### Spielzusammenfassung anzeigen (`/history/{gameId}`)

| Endpunkt | Name setzen / registrieren (`/history/{gameId}`) |
| - | - |
| Pfad | `/name` |
| HTTP-Methode | GET |
| Path Param | `gameId` |
| Response Body Type | `application/json` |
| Response Body Beschreibung | Spielzusammenfassung |

Response Body Beispiel:
```

```

# WebSocket

| WebSocket | |
| - | - |
| Technologie | STOMP |
| Endpunkt | `/ws` |
| Verwendung | Der WebSocket wird verwendet, um den Spielern immer ohne wiederholende HTTP-Requests den aktuellen Spielstand zuzuschicken |

## Connect Headers
Die User-Id (user-id:secret), die man durch die REST-Schnittstelle bekommt, muss dem STOMP-Connect als Header mitgegeben werden.

Header-Name: `user`

## Subscriptions (Events, die vom Client abonniert werden können

### Mein Name (`/user/private/name`)
Gibt den Namen des Spielers zurück und wird anschliessend immer ausgeführt, wenn der Name geändert wurde.

Beispiel-Response
```
Luca
```

### Mein Name (`/user/private/messages`)
Schickt Nachrichten an den Client, die dem User angezeigt werden sollen (Fehlermeldungen, Tips)

Beispiel-Response
```json
{
  "message": "Dies ist eine Nachricht",
  "redirectTo": "/history/5ef34d8c-e12e-4bd3-8d61-81556ef35652" // Optional
}
```

### Öffentliche Spiele (`/public/games`)
Zeigt öffentliche Spiele an und schickt updates.

Beispiel-Response
```json
[
  {
    "id": "5ef34d8c-e12e-4bd3-8d61-81556ef35652",
    "creator": "Luca",
    "players": "1"
  }
]
```

### Spiel (`/public/game/{gameId}`)
Wenn man einem Spiel noch nicht gejoint ist, wird versucht zu joinen. Zeigt Spiel an und schickt Updates. Bei Updates wird jeweils nicht mehr das ganze Spiel, sondern nur noch Teile geschickt. Fehlermeldungen werden an `/user/private/messages` geschickt, sofern es abonniert wurde.

Beispiel-Response
```json
{
   "id":"0765fead-2766-46e8-a4fa-03237f08baad",
   "teams":[
      {
         "index":0,
         "players":[
            {
               "id":"078990eb-69a1-4338-abba-bae1c878b61b",
               "name":"Peter"
            },
            {
               "id":"e66c838b-ec4a-43cc-b718-3b637cc74631",
               "name":"Luca"
            }
         ]
      },
      {
         "index":1,
         "players":[
            {
               "id":"2af2aca4-0131-4d6f-ba24-9cb4925528be",
               "name":"Lars"
            },
            {
               "id":"4ac791da-448d-4095-ab78-0703fe31d9b1",
               "name":"Paul"
            }
         ]
      }
   ],
   "started":true,
   "match":{
      "index":0,
      "announcer":{
         "id":"e66c838b-ec4a-43cc-b718-3b637cc74631",
         "name":"Luca"
      },
      "definitiveAnnouncer":{
         "id":"e66c838b-ec4a-43cc-b718-3b637cc74631",
         "name":"Luca"
      },
      "pushed":false,
      "type":"MERRY"
   },
   "round":{
      "index":0,
      "turnOf":{
         "id":"2af2aca4-0131-4d6f-ba24-9cb4925528be",
         "name":"Lars"
      },
      "finished":false,
      "moves":[
         {
            "index":0,
            "player":{
               "id":"e66c838b-ec4a-43cc-b718-3b637cc74631",
               "name":"Luca"
            },
            "card":{
               "color":"CLAMP",
               "value":"SEVEN"
            }
         },
         {
            "index":1,
            "player":{
               "id":"4ac791da-448d-4095-ab78-0703fe31d9b1",
               "name":"Paul"
            },
            "card":{
               "color":"SHIELD",
               "value":"NINE"
            }
         },
         {
            "index":2,
            "player":{
               "id":"078990eb-69a1-4338-abba-bae1c878b61b",
               "name":"Peter"
            },
            "card":{
               "color":"CLAMP",
               "value":"UNDER"
            }
         }
      ]
   },
   "scoreboard":{
      "teamOnePoints":10,
      "teamTwoPoints":0,
      "finished":false
   }
}
```

### Spiel wurde erstellt (`/user/private/game/created`)

Wird abgefeuert, wenn ein Spiel vom User erstellt wurde und enthält die Spiele-ID.

Beispiel-Response
```json
"5ef34d8c-e12e-4bd3-8d61-81556ef35652"
```

### Meine Hand (`/user/private/game/{gameId}/hand`)

Gibt die aktuellen Karten in der Hand des jeweiligen Spielers zurück und schickt Updates an den Spieler.

Beispiel-Response
```json
[
  {
    "color": "ACORN",
    "value": "TEN"
  }
]
```
[Alle Jass-Karten](https://github.com/lucbu01/jass/blob/main/backend/src/main/java/ch/bbzw/jass/helper/JassCards.java)

## Messages (Nachrichten vom Client an den Server)

### Spiel erstellen (`/public/game/create`)

Erstellt ein Spiel. Die Spiele-ID wird dann an `/user/private/game/created` geschickt, sofern es abonniert wurde.

### Öffentliches Spiel erstellen (`/public/game/create-public`)

### Spiel starten (`/public/game/{gameId}/start`)

Versucht ein Spiel zu starten. Fehlermeldungen werden an `/user/private/messages` geschickt, sofern es abonniert wurde.

Erstellt ein öffentliches Spiel. Die Spiele-ID wird dann an `/user/private/game/created` geschickt, sofern es abonniert wurde.

### Ansagen (`/public/game/{gameId}/announce`)

Versucht eine Farbe anzusagen. Fehlermeldungen werden an `/user/private/messages` geschickt, sofern es abonniert wurde.

Beispiel Request
```json
"UPSIDE_DOWN"
```
[Alle Ansagemöglichkeiten](https://github.com/lucbu01/jass/blob/main/backend/src/main/java/ch/bbzw/jass/model/JassMatchType.java)

### Schieben (`/public/game/{gameId}/shift`)

Versucht zu schieben. Fehlermeldungen werden an `/user/private/messages` geschickt, sofern es abonniert wurde.

### Spielen (`/public/game/{gameId}/play`)

Versucht, eine Karte zu spielen. Fehlermeldungen werden an `/user/private/messages` geschickt, sofern es abonniert wurde.

Beispiel Request
```json
{
  "color": "ACORN",
  "value": "TEN"
}
```
[Alle Jass-Karten](https://github.com/lucbu01/jass/blob/main/backend/src/main/java/ch/bbzw/jass/helper/JassCards.java)
