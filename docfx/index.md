# Overview

This project allows for Xunit tests that can determine during execution that they should report a "skipped" result.
This can be useful when a precondition is not satisfied, or the test is over functionality that does not exist on the platform being tested.

Install it from NuGet:

[![NuGet package](https://img.shields.io/nuget/v/xunit.skippablefact.svg)](https://nuget.org/packages/xunit.skippablefact)

```console
dotnet add package Xunit.SkippableFact
```

## Highlights

- Report a test as skipped from a runtime check, an attribute, or a thrown exception.
- Skip facts or individual theory cases, and include the reason in the test log.
- This package targets Xunit v2. Xunit v3 has skipping built in.

See [Features](docs/features.md) for the full list.

## Getting started

[Get started](docs/getting-started.md) with installation and a first example.
