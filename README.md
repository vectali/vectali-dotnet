<a href="https://vectali.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-dark.svg#gh-dark-mode-only">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-light.svg#gh-light-mode-only">
    <img alt="Vectali" width="240" src="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-light.svg">
  </picture>
</a>

# Vectali C# / .NET SDK

Official .NET client for converting raster artwork to clean SVG, PDF, EPS, and DXF vectors. Requires .NET 8+.

[Documentation](https://vectali.com/docs/) · [Code Examples](https://vectali.com/docs/code-examples/) · [API Keys](https://app.vectali.com/api) · [Pricing](https://vectali.com/pricing/#api) · [API Reference](./REFERENCE.md)

## Install

Build from this GitHub release (`v0.3.1`) and reference `src/Vectali.Client/Vectali.Client.csproj`:

```bash
git clone --branch v0.3.1 https://github.com/vectali/vectali-dotnet.git
cd vectali-dotnet && dotnet build src/Vectali.Client/Vectali.Client.csproj
```

> Every Vectali account includes **3 free hosted API trial conversions** so you can test end-to-end before choosing a plan.

## Quickstart

```csharp
using Vectali.Client;

using var client = new VectaliClient(Environment.GetEnvironmentVariable("VECTALI_API_KEY")!);
var result = await client.ConvertAsync("logo.png");

await File.WriteAllTextAsync("logo.svg", result.Svg);
await File.WriteAllBytesAsync("logo.pdf", await client.DownloadAsync(result.ConversionId, "pdf"));
```

## Key Methods & Dependency Injection

- `ConvertAsync(...)` accepts a file path, `byte[]`, or `Stream` (borrowed streams remain open) with optional `filename`, `contentType`, and `idempotencyKey`.
- `DownloadAsync(conversionId, format)` returns in-memory `byte[]` for `"svg"`, `"pdf"`, `"eps"`, or `"dxf"`.
- `GetAllowanceAsync()` and `HealthAsync()` inspect credits and public API status.
- For ASP.NET Core / DI, import `Vectali.Client.Extensions` and call `services.AddVectali(apiKey)` to register a container-managed `VectaliClient`.
- Failures throw `VectaliException` with HTTP status, response headers, and response body.

## Limits & Billing

| Limit | Value |
| --- | --- |
| Input formats | PNG, JPG, GIF, BMP, WebP |
| Output formats | SVG, PDF, EPS, DXF |
| Max file size | 10 MiB |
| Max resolution | 4,000,000 pixels (4096 px max per side) |
| Billing | 3 free hosted trial conversions included; 1 credit per successful conversion, downloads are free |

- **Idempotent retries:** Every conversion accepts an `Idempotency-Key` (auto-generated UUID v4 if omitted). Reuse the same key and image bytes after an uncertain network error to avoid double-charging.
- **No automatic retries:** Failed requests raise a structured error with HTTP status, `X-Vectali-Request-Id`, and `Retry-After`.
- **Server-side only:** Keep `VECTALI_API_KEY` in server environment variables, never in browser code, prompts, or Git.
- **Safe transport defaults:** 260-second timeout, redirects disabled, and cookies ignored.

---

Apache-2.0 · Source & tests in [vectali/api-tooling](https://github.com/vectali/api-tooling) (`v0.3.1`).
