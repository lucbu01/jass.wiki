# REST Schnittstelle

| REST Schnittstelle | |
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


