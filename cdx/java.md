# `cdx:java` Namespace Taxonomy

This is the namespace for official CycloneDX properties related to the Java platform, independent of the build tool or repository that delivered a component. For properties specific to the Maven ecosystem, please refer to the [`cdx:maven` namespace](maven.md).

The official rules and processes apply - see [parent document](../cdx.md).

----

| Namespace | Description |
|-----------|-------------|
| `cdx:java:module` | Namespace for properties of the [Java module](https://docs.oracle.com/javase/specs/jls/se9/html/jls-7.html#jls-7.7) that a component declares. |

## `cdx:java:module` Namespace Taxonomy

| Property | Description |
|----------|-------------|
| `cdx:java:module:name` | The name that the component declares as a Java module: the name in its `module-info.class`, or else the value of the `Automatic-Module-Name` attribute of its manifest. MUST NOT be a name that a runtime derives from the file name. _Non-empty string value_. MAY appear only once. |
| `cdx:java:module:version` | The version recorded in the component's `module-info.class`, if any. It can differ from the component's `version`. MUST NOT be a version that a runtime derives from the file name. _Non-empty string value_. MAY appear only once. |
