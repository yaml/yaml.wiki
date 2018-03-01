## Types -> Schema

http://blogs.perl.org/users/tinita/2018/01/introduction-to-yaml-schemas-and-tags.html

## Removed Maximum Length of Mapping Keys in Flow Mappings

```
{ "key with more than 1024 characters": "value" }
```

## No Space required after Colon (when key is quoted) in Flow Mappings

```
- { "key":"value" }
- { "key":value }
```

## Allow escaping Slash in double quoted Strings

```
"unescaped / slash": "escaped \/ slash"
```