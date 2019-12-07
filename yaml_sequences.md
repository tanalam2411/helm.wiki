### Sequences

Sequences:
- Lists, arrays, collections
- Denoted with a dash and a space`(- )
- Can be combined with mappings
  - "Mapping of sequences"
  - "Sequences of mappings"


Block style:
```yaml
roles:
  - webserver
  - wp_database
```

Flow style:
```yaml
roles: [ webserver, wp_database ]
```
- Cannot be:
  - Blank
  - Nested without mapping

Not allowed:
```yaml
- playbooks
  - wordpress
  - 
  mysql
```
- No `:` after playbooks
- Empty sequence