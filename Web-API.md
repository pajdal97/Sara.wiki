## Action
- /api/action <br>
Slouží pro updatování statusu objektu.<br>
`token` - Klíč k autorizaci<br>
`type` - Typ objektu u kterého se má akce provést {door|light|atd...}<br>
`status` - Hodnota pro akci, např.: close, open, on, off.<br>
`find_by` - Typ hodnoty podle kterého se má vyhledat objekt {id|name|type|recently_update}<br>
`find_v` - Identifikátor objektu který se má upravit<br>
<br>

- /api/get <br>
Slouží pro vypsání hodnot u objektu.<br>
`token` - Klíč k autorizaci<br>
`type` - Typ objektu u kterého se má akce provést {door|light|atd...}<br>
`find_by` - Typ hodnoty podle kterého se má vyhledat objekt {id|name|type|recently_update}<br>
`find_v` - Identifikátor objektu který se má upravit<br>
## Typy objektů
### `door`
- `open` - Otevřeno
- `close` - Zavřeno
- `middle` - Jiné

### `light`
- `on` - Zapnuté světlo
- `off` - Vypnuté světlo

## Error codes
- `undefined_find` - Nebyl zadán identifikátor položky<br>
- `undefined_find_type` - Nebyl zadán typ podle kterého se položka vyhledá {id|name|type|recently_update}<br>
- `wrong_value` - Špatně zadaný status objektu<br>
- `undefined_type` - Špatně zadaný typ objektu<br>
