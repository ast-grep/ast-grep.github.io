## Speed up Barrel Import <Badge type="tip" text="Has Fix" />

* [Playground Link](/playground#eyJtb2RlIjoiQ29uZmlnIiwibGFuZyI6InR5cGVzY3JpcHQiLCJxdWVyeSI6IiIsInJld3JpdGUiOiIiLCJjb25maWciOiIjIEZpbmQgb25seSBub24tZW1wdHksIHNpbXBsZSBuYW1lZCBpbXBvcnRzLlxucnVsZTpcbiAgcGF0dGVybjogaW1wb3J0IHskJCRJREVOVFN9IGZyb20gJy4vYmFycmVsJ1xuICBoYXM6XG4gICAgc3RvcEJ5OiBlbmRcbiAgICBraW5kOiBpbXBvcnRfc3BlY2lmaWVyXG4gIG5vdDpcbiAgICBoYXM6XG4gICAgICBzdG9wQnk6IGVuZFxuICAgICAgYW55OlxuICAgICAgLSBraW5kOiBjb21tZW50XG4gICAgICAtIGtpbmQ6IGltcG9ydF9hdHRyaWJ1dGVcbiAgICAgIC0ga2luZDogaW1wb3J0X3NwZWNpZmllclxuICAgICAgICBhbnk6XG4gICAgICAgIC0gaGFzOlxuICAgICAgICAgICAgZmllbGQ6IGFsaWFzXG4gICAgICAgICAgICBraW5kOiBpZGVudGlmaWVyXG4gICAgICAgIC0gcmVnZXg6ICdedHlwZVxccysnXG5yZXdyaXRlcnM6XG4tIGlkOiByZXdyaXRlLWlkZW50aWZpZXJcbiAgcnVsZTpcbiAgICBwYXR0ZXJuOiAkSURFTlRcbiAgICBraW5kOiBpZGVudGlmaWVyXG4gIGZpeDogaW1wb3J0ICRJREVOVCBmcm9tICcuL2JhcnJlbC8kSURFTlQnXG50cmFuc2Zvcm06XG4gIElNUE9SVFM6XG4gICAgcmV3cml0ZTpcbiAgICAgIHJld3JpdGVyczogW3Jld3JpdGUtaWRlbnRpZmllcl1cbiAgICAgIHNvdXJjZTogJCQkSURFTlRTXG4gICAgICBqb2luQnk6IFwiXFxuXCJcbmZpeDogJElNUE9SVFMiLCJzb3VyY2UiOiJpbXBvcnQge2EsIGIsIGN9IGZyb20gJy4vYmFycmVsJ1xuaW1wb3J0IHtkIGFzIGFsaWFzRH0gZnJvbSAnLi9iYXJyZWwnXG5pbXBvcnQge3R5cGUgRX0gZnJvbSAnLi9iYXJyZWwnXG5pbXBvcnQge30gZnJvbSAnLi9iYXJyZWwnIn0=)

### Description

A [barrel import](https://adrianfaciu.dev/posts/barrel-files/) is a way to consolidate the exports of multiple modules into a single convenient module that can be imported using a single import statement. For instance, `import {a, b, c} from './barrel'`.

It has [some](https://vercel.com/blog/how-we-optimized-package-imports-in-next-js) [benefits](https://marvinh.dev/blog/speeding-up-javascript-ecosystem-part-7/) to import each module directly from its own file without going through the barrel file.
Such as reducing [bundle size](https://dev.to/tassiofront/barrel-files-and-why-you-should-stop-using-them-now-bc4), improving building time or avoiding [conflicting names](https://flaming.codes/posts/barrel-files-in-javascript/).

This example assumes each named export comes from a file with a matching name and a default export, and that skipping the barrel does not skip required side effects. It leaves aliased and type-only imports, import attributes, comments, and empty imports unchanged.

<!-- Use YAML in the example. Delete this section if use pattern. -->
### YAML
```yaml
id: speed-up-barrel-import
language: typescript
# Find only non-empty, simple named imports.
rule:
  pattern: import {$$$IDENTS} from './barrel'
  has:
    stopBy: end
    kind: import_specifier
  not:
    has:
      stopBy: end
      any:
      - kind: comment
      - kind: import_attribute
      - kind: import_specifier
        any:
        - has:
            field: alias
            kind: identifier
        - regex: '^type\s+'
rewriters:
- id: rewrite-identifier
  rule:
    pattern: $IDENT
    kind: identifier
  fix: import $IDENT from './barrel/$IDENT'
transform:
  IMPORTS:
    rewrite:
      rewriters: [rewrite-identifier]
      source: $$$IDENTS
      joinBy: "\n"
fix: $IMPORTS
```

### Example

```ts {1}
import {a, b, c} from './barrel'
import {d as aliasD} from './barrel'
import {type E} from './barrel'
import {} from './barrel'
```

### Diff
<!-- use // [!code --] and // [!code ++] to annotate diff -->
```ts
import {a, b, c} from './barrel' // [!code --]
import a from './barrel/a' // [!code ++]
import b from './barrel/b' // [!code ++]
import c from './barrel/c' // [!code ++]
import {d as aliasD} from './barrel'
import {type E} from './barrel'
import {} from './barrel'
```


### Contributed by
[Herrington Darkholme](https://x.com/hd_nvim)
