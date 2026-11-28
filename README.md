# Vectali C# / .NET SDK

Generated from Vectali's published OpenAPI contract. Upload PNG/JPG/GIF/BMP/WebP artwork and retrieve SVG, PDF, EPS or DXF. [API keys](https://app.vectali.com/api) · [Generated API reference](./REFERENCE.md) · [Generator and release pipeline](https://github.com/vectali/api-tooling).

This GitHub source release is version 0.2.0. Package registry publication is separate; no Maven Central, NuGet, Packagist or RubyGems listing is claimed. Go uses GitHub version tags.

Requires .NET 10. Build with `dotnet build src/Vectali.Client/Vectali.Client.csproj`, then add that project as a project reference. The client returns typed response objects; check the status before using a success model.

```csharp
var services = new ServiceCollection();
services.AddLogging();
services.AddApi(options => options.AddTokens(new BearerToken(Environment.GetEnvironmentVariable("VECTALI_API_KEY")!)));
using var provider = services.BuildServiceProvider();
var api = provider.GetRequiredService<IDefaultApi>();
using var image = File.OpenRead("logo.png");
var response = await api.ConvertImageAsync(new FileParameter(image, "logo.png", "image/png"), "your-unique-request-uuid");
if (!response.IsOk) throw new Exception($"Conversion failed: {response.StatusCode}");
var result = response.Ok()!;
var download = await api.GetVectorAsync(result.ConversionId, "pdf");
if (!download.IsOk) throw new Exception($"Download failed: {download.StatusCode}");
using var pdf = download.Ok()!;
using var destination = File.Create("logo.pdf");
await pdf.CopyToAsync(destination);
```

The Vectali configuration extension sets a 260-second timeout and disables redirect following. Its enum converter uses the generated contract mappings for plan names. Import Vectali.Client.Api, Vectali.Client.Client, Vectali.Client.Extensions and Microsoft.Extensions.DependencyInjection.

See the executable example in `verification/` and language-specific generated reference for client construction and method signatures. Tests use a local HTTP fixture and spend no real conversion credits.

Every language exposes health, allowance, multipart convertImage and binary getVector operations. A successful conversion spends one existing API credit. Downloads do not consume another conversion credit. Free browser exports are separate from API allowance. Limits: 10 MiB, 4,000,000 pixels and 4096 per side.

Keep bearer API keys on your server. Set a timeout of at least 260 seconds, disable redirect following, and do not add automatic conversion retries. Pass a unique Idempotency-Key and reuse both it and the original image bytes after an uncertain failure. Inspect error status, X-Vectali-Request-Id and Retry-After before deciding what to do next. Binary downloads may use a temporary file or stream depending on the language; close and remove temporary files when finished.

Generated files are updated by verified release events. Edit the generator configuration or tests in api-tooling rather than this distribution. Provenance records the contract hash, generator artifact digest, reviewed tooling revision and target configuration.
