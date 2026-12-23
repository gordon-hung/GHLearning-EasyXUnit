# ghlearning-xunit-sample

[![.NET](https://github.com/gordon-hung/ghlearning-xunit-sample/actions/workflows/dotnet.yml/badge.svg)](https://github.com/gordon-hung/ghlearning-xunit-sample/actions/workflows/dotnet.yml) [![codecov](https://codecov.io/github/gordon-hung/ghlearning-xunit-sample/graph/badge.svg)](https://codecov.io/github/gordon-hung/ghlearning-xunit-sample)

**English** | [繁體中文](README.zh-TW.md)

A minimal example of unit testing with [xUnit.net](https://github.com/xunit/xunit): a small `CalculatorUtensil` class with static methods and a test project that covers it with data-driven `[Theory]` tests and `[InlineData]` cases.

## Project structure

| Project | Content |
|---|---|
| `src/GHLearning.XUnitSample.Core` | `CalculatorUtensil` - the code under test |
| `test/GHLearning.XUnitSample.CoreTests` | `CalculatorUtensilUnitTest` - `[Theory]` + `[InlineData]` tests |

```csharp
[Theory]
[InlineData(1, 1, 2)]
[InlineData(1, 2, 3)]
public void Plus_Int_When_One_Plus_One_Result_Two(int numberOne, int numberTwo, int expected)
{
    var actual = CalculatorUtensil.Plus(numberOne, numberTwo);

    Assert.Equal(expected, actual);
}
```

`CalculatorUtensil` provides `Plus` and `Minus` overloads for `int` and `decimal`, and each overload has its own theory.

## Getting started

Prerequisite: [.NET 11 SDK](https://dotnet.microsoft.com/download).

```bash
dotnet test
```

## About xUnit.net

xUnit.net is a free, open-source, community-focused unit testing tool for .NET. Written by the original inventor of NUnit v2, it is the latest technology for unit testing C# and F# (other .NET languages may work but are unsupported). It works with Visual Studio, Visual Studio Code, ReSharper, CodeRush and TestDriven.NET. It is part of the [.NET Foundation](https://dotnetfoundation.org/) and is licensed under [Apache 2](https://opensource.org/licenses/Apache-2.0).

- Documentation: [xunit.net](https://xunit.net/)
- Getting started with [.NET](https://xunit.net/docs/getting-started/netcore/cmdline)

## For AI agents

See [AGENTS.md](AGENTS.md) for repository conventions and commands.
