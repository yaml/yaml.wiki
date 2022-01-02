The changes between YAML versions can be found in this socument: https://yaml.org/spec/1.2.2/ext/changes/

***

For history, below you can find a list I started to collect all changes:


## 1) Types -> Schema

* https://perlpunk.github.io/yaml-test-schema/schemas.html
* http://blogs.perl.org/users/tinita/2018/01/introduction-to-yaml-schemas-and-tags.html

## 2) Removed Maximum Length of Mapping Keys in Flow Mappings

```
{ "key with more than 1024 characters": "value" }
```

## 3) No Space required after Colon (when key is quoted) in Flow Mappings

```
- { "key":"value" }
- { "key":value }
```

## 4) Allow escaping Slash in double quoted Strings

```
"unescaped / slash": "escaped \/ slash"
```

## 5) Explicit document end marker is always needed before a directive

In 1.1 this was allowed:
```
--- "foo"
%YAML 1.1
--- bar
```

It was not allowed for plain scalars, though:
```
--- foo
%YAML 1.1
--- bar
```

In 1.2, you always have to add `...`:

```
--- foo
...
%YAML 1.1
--- bar
```

## 6) Directives are not global anymore

TODO

YAML 1.1 https://yaml.org/spec/1.1/#id898785 says:

> If the document specifies no directives, it is parsed using the same settings as the previous document. If the document does specify any directives, all directives of previous documents, if any, are ignored.

YAML 1.2 does not have that sentence anymore.

## Other

TODO
Include missing things from
https://eemeli.org/yaml/#version-differences