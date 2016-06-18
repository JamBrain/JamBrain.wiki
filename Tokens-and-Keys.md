
## Authentication/Session Keys
```
"A|user_id|session_timestamp" = Unique Hash;
```

## Item Keys
```
"I|item_id|D" = Item data + Item metadata;
"I|item_id|T" = Item timestamp of last change;
"I|item_id|S" = Item statistical data;
```

## User Keys
`U|user_id`