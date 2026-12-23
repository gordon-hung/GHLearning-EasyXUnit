# ghlearning-xunit-sample

[![.NET](https://github.com/gordon-hung/ghlearning-xunit-sample/actions/workflows/dotnet.yml/badge.svg)](https://github.com/gordon-hung/ghlearning-xunit-sample/actions/workflows/dotnet.yml) [![codecov](https://codecov.io/github/gordon-hung/ghlearning-xunit-sample/graph/badge.svg)](https://codecov.io/github/gordon-hung/ghlearning-xunit-sample)

[English](README.md) | **繁體中文**

以 [xUnit.net](https://github.com/xunit/xunit) 撰寫單元測試的精簡範例：一個小型的 `CalculatorUtensil` 類別，以及使用資料驅動 `[Theory]` 與 `[InlineData]` 測試它的測試專案。

## 專案結構

| 專案 | 內容 |
|---|---|
| `src/GHLearning.XUnitSample.Core` | `CalculatorUtensil`：被測試的程式碼 |
| `test/GHLearning.XUnitSample.CoreTests` | `CalculatorUtensilUnitTest`：`[Theory]` + `[InlineData]` 測試 |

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

`CalculatorUtensil` 提供 `int` 與 `decimal` 的 `Plus`、`Minus` 多載，每個多載各有一組 theory 測試。

## 快速開始

需求：[.NET 11 SDK](https://dotnet.microsoft.com/download)。

```bash
dotnet test
```

## 關於 xUnit.net

xUnit.net 是免費、開源、以社群為中心的 .NET 單元測試工具，由 NUnit v2 的原作者撰寫，是撰寫 C# 與 F# 單元測試的最新技術（其他 .NET 語言或許可用，但不在支援範圍）。它可搭配 Visual Studio、Visual Studio Code、ReSharper、CodeRush 與 TestDriven.NET 使用，隸屬於 [.NET Foundation](https://dotnetfoundation.org/)，並以 [Apache 2](https://opensource.org/licenses/Apache-2.0) 授權。

- 文件：[xunit.net](https://xunit.net/)
- [.NET 入門](https://xunit.net/docs/getting-started/netcore/cmdline)

## 給 AI agent

儲存庫慣例與指令請見 [AGENTS.md](AGENTS.md)。
