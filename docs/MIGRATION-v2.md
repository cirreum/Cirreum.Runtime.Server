# Cirreum.Runtime.Server v1 → v2 Migration

v2 moves the endpoint result-filter types out of the `Cirreum.Runtime.Extensions` namespace and into
`Cirreum.Runtime`, the namespace `DomainApplication` is declared in. `Cirreum.Runtime.Extensions` no
longer exists.

Nothing else changed: method names, parameters and behaviour are the same.

---

## Breaking change

| v1.x | v2.0 |
| --- | --- |
| `Cirreum.Runtime.Extensions.ResultFilterExtensions` (`MapApiEndpoints`, `WithResultFilter`) | `Cirreum.Runtime.ResultFilterExtensions` |
| `Cirreum.Runtime.Extensions.DisableResultFilterMetadata` | `Cirreum.Runtime.DisableResultFilterMetadata` |

This is a binary break: an assembly compiled against v1.x must be recompiled.

---

## Migration

1. Update the package reference to 2.0.0.
2. Remove every `using Cirreum.Runtime.Extensions;` and any `<Using Include="Cirreum.Runtime.Extensions" />`
   in a project file. The namespace is gone, so the directive no longer compiles.
3. Rebuild.

The package now adds a global using for `Cirreum.Runtime` to the application when `ImplicitUsings` is
enabled, so no replacement directive is needed. An application with `ImplicitUsings` disabled imports
`Cirreum.Runtime` itself, as it already does for `DomainApplication`.
