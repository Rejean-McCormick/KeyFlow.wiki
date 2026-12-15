# Engine API

[Home](Home) · [Architecture](Architecture) · [Ecosystem Integration](Ecosystem-Integration)

The reusable engine is a dependency-free JavaScript ES module located at web/engine.mjs. It is not an HTTP API or remotely deployed service.

## Exports

| Export | Responsibility |
| --- | --- |
| compile(blueprint, registry) | Resolve declarations into a model or return errors and warnings |
| translate(model, key, language) | Resolve a label, including explicit fallback or missing status |
| validate(model, answers) | Validate typed values against the compiled model |
| fieldTypes | List the field types supported by this candidate |

### Compile

Pass a supported blueprint object and a registry object containing fields, blocks and translations arrays.

The result is shaped as:

```javascript
{ ok: true, errors: [], warnings: [], model: /* compiled model */ }
```

or, on a recognized compilation error:

```javascript
{ ok: false, errors: [{ path: "blocks[0]", message: "..." }], warnings: [] }
```

The model contains form metadata, languages, resolved blocks, a translations Map and the declared workflow. Use the model returned by a successful compile rather than constructing one manually.

The current compiler is a preliminary contract interpreter, not a complete hostile-input sandbox. Callers should bound inputs, validate trusted registries, and handle unexpected exceptions.

### Translate

```javascript
const label = translate(model, "field.measurement_value.label", "en");
// { text: "Value", language: "en", status: "draft" }
```

If a locale is missing, the lookup may yield English with status fallback, or the original key with language null and status missing.

### Validate

Pass an answer object keyed by stable field ID. On success:

```javascript
{ ok: true, errors: [], values: /* validated answer object */ }
```

On invalid answers, the function returns ok false and error paths. Consumers must not treat results as accepted institutional submissions. Server-side business rules and permissions remain mandatory for official operations.

## Run a Node example

From the KeyFlow root, the following script can be saved as example.mjs and executed with node example.mjs.

```javascript
import { readFile } from "node:fs/promises";
import { compile, translate, validate } from "./web/engine.mjs";

const load = async (path) =>
  JSON.parse(await readFile(new URL(path, import.meta.url), "utf8"));
const registry = await load("./web/registry.json");
const blueprint = await load("./web/sample.json");

const result = compile(blueprint, registry);
if (!result.ok) {
  console.error(result.errors);
  process.exit(1);
}

console.log(translate(result.model, "field.measurement_value.label", "en"));

const checked = validate(result.model, {
  measurement_name: "Synthetic measurement",
  measurement_value: 23.4,
  measurement_unit: "unit.celsius",
  standard_uncertainty: 0.2
});

console.log(checked);
process.exitCode = checked.ok ? 0 : 1;
```

## Web consumer pattern

A consumer compiles a definition, renders the resolved field types through its own design adapter, collects typed values, displays validation errors beside the relevant fields and forwards the validated values only through an authorized native command.

Do not turn a blueprint into executable JavaScript, execute expressions embedded in input, or map a local validation success to an external workflow transition.

The module interface is currently experimental. Pin the version, verify contracts and test consumers before relying on it. No npm publication or semver stability guarantee is established.
