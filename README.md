# Vectali C# / .NET SDK

Generated from Vectali's published OpenAPI contract. Upload PNG/JPG/GIF/BMP/WebP artwork and retrieve SVG, PDF, EPS or DXF. [API keys](https://app.vectali.com/api) · [Generated API reference](./REFERENCE.md) · [Generator and release pipeline](https://github.com/vectali/api-tooling).

This GitHub source release is version 0.3.0. Package registry publication is separate; no Maven Central, NuGet, Packagist or RubyGems listing is claimed. Go uses GitHub version tags.

Requires .NET 8+. Build with `dotnet build src/Vectali.Client/Vectali.Client.csproj` and add a project reference.

```csharp
using Vectali.Client;
using var client = new VectaliClient(Environment.GetEnvironmentVariable("VECTALI_API_KEY")!);
var result = await client.ConvertAsync("logo.png");
byte[] pdf = await client.DownloadAsync(result.ConversionId, "pdf");
await File.WriteAllBytesAsync("logo.pdf", pdf);
```

ConvertAsync accepts paths, byte[] or Stream with optional filename, contentType and idempotencyKey. Borrowed streams stay open. DownloadAsync/GetVectorAsync return byte[]. Optional constructor arguments set baseUrl and timeout. VectaliException retains status, headers and the response body. For dependency injection, import Vectali.Client.Extensions and call services.AddVectali(apiKey), then resolve VectaliClient; the container disposes it.

See the executable example in `verification/` and language-specific generated reference for client construction and method signatures. Tests use a local HTTP fixture and spend no real conversion credits.

Every facade exposes health, allowance, multipart conversion and in-memory vector downloads. A successful conversion spends one existing API credit. Downloads do not consume another conversion credit. Free browser exports are separate from API allowance. Limits: 10 MiB, 4,000,000 pixels and 4096 per side.

The facade configures bearer auth, a 260-second timeout, disabled redirects and no cookies. Health is public and sends no bearer token. Keep API keys on your server. There are no automatic conversion retries. Pass a unique Idempotency-Key and reuse both it and the original image bytes after an uncertain failure. Inspect error status, X-Vectali-Request-Id and Retry-After before deciding what to do next. Downloads return in-memory bytes. The facade owns and cleans up internal upload/download files, including on failure; callers never manage temporary files.

Generated files are updated by verified release events. Edit the generator configuration or tests in api-tooling rather than this distribution. Provenance records the contract hash, generator artifact digest, reviewed tooling revision and target configuration.
