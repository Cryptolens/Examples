# Devolens Software Licensing Examples for C#, VB.NET and Java

These projects show how to use [Devolens](https://devolens.com/) (formerly Cryptolens) to activate license keys, verify signed licenses offline and keep track of usage. Choose a project by the task you want to implement.

## Quick start

| Task | Example project | Guide |
| --- | --- | --- |
| Activate a key when the application starts | [C#](key-verification/c%23/) | [Key verification](https://help.cryptolens.io/examples/key-verification) |
| Save an activation and verify it on the next launch | [C#](offline-verification/c%23/), [VB.NET](offline-verification/vbnet/), [Java](offline-verification/java/) | [Offline verification](https://help.cryptolens.io/examples/offline-verification) |
| License a library used by other developers | [C# library and test app](sdk-licensing/c%23/) | [SDK licensing](https://github.com/Cryptolens/sdk-licensing) |

> Some projects use earlier SDK versions. For current installation instructions and method signatures, see the [Devolens .NET SDK](https://github.com/Cryptolens/cryptolens-dotnet) or the [Devolens Java SDK](https://github.com/Cryptolens/cryptolens-java).

## Projects

### Working offline

If your application can connect once, start with [offline verification](offline-verification/). For a customer site where workstations cannot reach the internet, see the air-gapped examples in [C#](air-gapped/c%23/) and [VB.NET](air-gapped/vb.net/).

### Usage-based licensing and feature tracking

The [Java usage example](usage-based/java/src/Main.java) creates a data object and shows how to increase and decrease a counter. Use this pattern for [prepaid credits](https://help.cryptolens.io/licensing-models/usage-based). To learn which features customers use, [record feature events](https://help.cryptolens.io/examples/data-collection) separately. Reporting an event leaves the balance unchanged.

### Desktop applications and Unity

- [Digital Tools Collection](Digital%20Tools%20Collection/) shows how a VB.NET application uses license keys.
- [User login](Digital%20Tools%20Collection%20User%20Login%20Auth/) shows how customers can sign in to the same application with their account.
- [Unity](unity/) shows how to check a license in a Unity project.

### Settings and payments

- [Read application settings](app-settings-data-objects/) from data objects.
- [Check whether a payment succeeded](payments/check-if-payment-successful/) in C#.

## AI-assisted integration

Use the [Devolens skills](https://help.cryptolens.io/getting-started/build-with-ai) with your coding assistant to adapt one of these examples to your project and installed SDK version. The [Devolens MCP server](https://help.cryptolens.io/getting-started/mcp) lets an assistant work with your account using the permissions you grant.
