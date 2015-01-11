# Welcome to the [`jqnpm`](https://github.com/joelpurra/jqnpm) wiki!

Please edit as you see fit - open source is a collaborative effort.

- [Introduction to `jqnpm`](https://github.com/joelpurra/jqnpm)
- [How develop/debug `jqnpm`](https://github.com/joelpurra/jqnpm/blob/master/BUILDING.md)
- [How to contribute to `jqnpm`](https://github.com/joelpurra/jqnpm/blob/master/CONTRIBUTE.md)

## List of `jqnpm` compatible packages

- https://github.com/joelpurra/jq-fallbacks
- https://github.com/joelpurra/jq-object-sorting
- https://github.com/joelpurra/jq-key-counter
- https://github.com/joelpurra/jq-dry
- https://github.com/joelpurra/jq-stress
- [*Your package here!*](https://github.com/joelpurra/jqnpm/wiki/Home/_edit)

See the listed packages for inspiration, as well as [the `jq.json` template](https://github.com/joelpurra/jqnpm/blob/master/BUILDING.md#larger-jqjson-example).

### Example usage

In your package/project folder `jq-cool-tool`, run `jqnpm init && jqnpm install joelpurra/jq-object-sorting`, in `jq-cool-tool/jq/main.jq` add `import "joelpurra/jq-object-sorting" as ObjectSorting;` and use with `{ "b": 50, "a": 100} | ObjectSorting::byValueDesc` to get `{ "a": 100, "b": 50 }`.
```