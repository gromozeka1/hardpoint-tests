---
name: framework-local
description: Run the test suite against the sibling framework source checkout.
---

# Local Framework Development

Use the sibling framework checkout for unreleased framework changes:

```sh
dotnet test Tests/Tests.csproj -p:UseLocalFramework=true
```

Leave `UseLocalFramework` disabled for package-behaviour CI and NuGet validation.
