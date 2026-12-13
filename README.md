# ProjectDocumenter

A .NET app that reads a codebase and writes documentation for it with a local AI model. There is a Windows desktop app and a command-line version.

I built it to answer a question I had: can a small model running on my own machine write documentation worth keeping? Everything runs locally through Ollama, so no source code leaves the machine.

## What it does

1. Takes a source: a GitHub URL, which it shallow-clones, or a folder on disk.
2. Walks the code files and asks the model to explain each one.
3. Builds a project tree, a file-by-file summary and a generated README.
4. Looks for SQL and SQLite files and asks the model to describe the schema.
5. Writes the result as HTML and as a PDF.

## Requirements

- Windows 10 or 11 for the desktop app, which is WinForms
- .NET 8 SDK
- Docker Desktop, because the CLI starts Ollama in a container for you
- Git, for the GitHub URL path
- A pulled model. The default is `qwen2.5-coder:1.5b`.

## Running it

Command line:

```
dotnet run --project Documenter/ProjectDocumenter.CLI -- analyze --url https://github.com/OmarAshraf01/alx-zero_day --output ./out
dotnet run --project Documenter/ProjectDocumenter.CLI -- analyze --path "C:\code\myproject" --output ./out
```

`--url` or `--path` is required. `--output` defaults to `Documentation` inside the current directory. The PDF lands at `<output>/Documentation/Documentation.pdf` and the copied or cloned source at `<output>/Source`.

Desktop app:

```
dotnet run --project Documenter/Documenter.csproj
```

Pick GitHub or local, choose where to save, press Generate. Progress and phase are shown while it runs and it can be cancelled.

Before analysing, the CLI starts Docker Desktop if it is not running, then creates or starts a container called `ai-server` from the `ollama/ollama` image on port 11435. The model is called at `http://localhost:11435`.

## How it works

Six projects, wired through Microsoft dependency injection: the WinForms app, the CLI, Core, Models, Services and the test project.

- `StreamingCodeAnalyzer` walks the files, skips `node_modules`, `.git`, `bin`, `obj`, `packages` and similar, ignores files over 10MB, and asks the model about up to four files at a time.
- `EnhancedRagService` adds context to a prompt. If a file name appears as a whole word in the code being explained, it prepends the first 1500 characters of that file, up to three files. It is file-name matching, not embeddings and not a vector store.
- `FileHashCache` keys a cached answer on a hash of the file content, in memory and on disk, so a second run only asks about files that changed.
- `OllamaProvider` posts to the Ollama generate API and streams the reply back.
- `DockerManager` starts Docker Desktop, creates the container, starts it.
- `DocumentationOrchestrator` runs the phases: fetch source, analyse files, build the tree, analyse the database files, generate a README, render the document.
- `PdfGenerator` turns the markdown into HTML with Markdig and prints it with PuppeteerSharp.

## Structure

```
Documenter/
  Documenter/                     WinForms app, net8.0-windows
  ProjectDocumenter.Core/         interfaces
  ProjectDocumenter.Models/       models and settings
  ProjectDocumenter.Services/     analyser, RAG, cache, Ollama, Docker, export
  ProjectDocumenter.CLI/          command line entry point
  ProjectDocumenter.Tests/        test project
```

## What is rough

- The test project holds one empty test. There are no real tests yet.
- `FileHashCache` is described as an LRU cache, but nothing evicts entries. `MaxCacheSizeBytes` and `CacheTtlHours` are loaded from settings and never enforced, so the cache keeps growing.
- `ChunkSizeBytes` is in the settings and unused. Files are read whole up to the 10MB cap, and anything larger is skipped without a word.
- The desktop app is Windows-only. The CLI would run on any .NET 8 platform, but the Docker auto-start path assumes Docker Desktop on Windows.
- The test project targets net10.0 while everything else targets net8.0. Those should be the same version.
- The RAG step only finds a dependency when its file name is written out in the code, so it misses most real ones.
