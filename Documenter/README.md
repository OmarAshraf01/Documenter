# ProjectDocumenter

This folder is the .NET solution. The overview, requirements and honest list of what is unfinished live in the [repository README](../README.md).

## Projects

```
Documenter/                     WinForms desktop app (net8.0-windows)
ProjectDocumenter.Core/         interfaces
ProjectDocumenter.Models/       models and configuration
ProjectDocumenter.Services/     AI, analysis, caching, export, orchestration
ProjectDocumenter.CLI/          command line entry point
ProjectDocumenter.Tests/        test project, currently one empty test
```

## Build and run

```
dotnet build Documenter.slnx
dotnet run --project ProjectDocumenter.CLI -- analyze --path . --output ./out
dotnet run --project Documenter.csproj
```

Publish a single Windows executable:

```
dotnet publish Documenter.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true
```

## Services

| Service | What it does |
| --- | --- |
| `OllamaProvider` | Posts to the Ollama generate API at the configured endpoint and streams the reply. |
| `StreamingCodeAnalyzer` | Walks the files, skips build and dependency folders, ignores files over 10MB, four files at a time. |
| `FileHashCache` | Caches a model answer per file content hash, in memory and on disk. Nothing evicts entries. |
| `EnhancedRagService` | Prepends the first 1500 characters of up to three files whose name appears in the code being explained. File-name matching, not embeddings. |
| `DocumentationOrchestrator` | Runs the phases and writes the document. |
| `DockerManager` | Starts Docker Desktop and creates or starts the `ai-server` Ollama container. |
| `PdfGenerator` | Markdig to HTML, then PuppeteerSharp to PDF. |

## Configuration

Settings are plain objects in `ProjectDocumenter.Models/Configuration/AppSettings.cs`.

- AI: endpoint `http://localhost:11435`, model `qwen2.5-coder:1.5b`, three concurrent requests, 300 second timeout.
- Performance: four parallel file analyses, 10MB file cap.
- Caching: on by default, `.cache` directory. The TTL and size fields are not enforced.

## Adding things

Write a class that implements one of the interfaces in `ProjectDocumenter.Core/Interfaces` (`IAiProvider`, `IDocumentGenerator`, `ICodeAnalyzer`, `ICacheService`, `IRagService`, `ISourceRepository`) and register it in the service collection in `Program.cs` or `Form1.cs`.
