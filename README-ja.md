# AIKernel.Demo

このリポジトリはAIKernelの実行可能なサンプル集です。収録サンプルの依存は `0.1.3` 系に固定しています。現行SDKは [AIKernelのNuGet一覧](https://www.nuget.org/profiles/AIKernel-NET) を参照してください。

[English README](README.md)

AIKernel.Demo は、AIKernel 0.1.3 package family の利用者向け sample workspace です。
AIKernel.Core の抽象を、console、API host、browser、VFS、PDP、pipeline、
replay-inspection demo として実際に見える形にします。

AIOS SDK において、AIKernel.Demo は OS の `/usr/share/examples` に相当する
公式 example workspace です。kernel runtime、provider、control、WASM、GPU、
tools layer を組み合わせ、独自の AIOS distribution を構築する流れを示します。

AIKernel には、公式 AIOS ディストリビューションである **AIKernel.Monolith** もあります。
Monolith は 0.1.x 系の安定化後に全 SDK layer を統合する標準 AIOS として
開発が開始されています。Demo はその layer を理解するための教材面を担います。

## リポジトリの役割

AIKernel.Demo は、application が Core、Kernel、Capability module、VFS、PDP、
pipeline、Replay inspection をどのように合成するかを示します。Demo 専用 code を
contract repository や runtime repository に入れません。

この repository は、完了した 0.1.0 prototype validation phase から、canonical な
Core、Control、Providers、Wasm、Tools、CUDA、GPU DTO contract を消費する
0.1.3 release line への移行を示します。

Demo は利用者側です。Runtime execution engine は AIKernel.Control に属します。
外部 Provider / Capability module は AIKernel.Providers または専用 runtime repository に
属します。CLI、replay、inspector、instrumentation は AIKernel.Tools に属します。

## プロジェクト

- `AIKernel.Demo.Console` - 1 回の inference pipeline を実行する最小 CLI demo。
  Kernel/Provider DI、`IInputNormalizer -> StructurePhase -> Provider ->
  OutputPolisher`、deterministic replay logging、Mock/OpenAI/Local provider 選択を扱います。
- `AIKernel.Demo.WebApi` - 固定のパイプライン要約を `GET /demo/pipeline` から
  JSONで返す最小のASP.NET Coreホスト。[Web API Demo](#web-api-demo)を参照してください。
- `AIKernel.Demo.Wasm` - Context、Execution、VFS 可視化、WebAssembly provider call、
  WebGPU CPU fallback、canonical GPU HUD / Aisthesis / spatial pass、
  DAG step animation、PromptRules signature verification の browser Playground。
- `AIKernel.Demo.Gpu` - canonical GPU の raw-framebuffer Aisthesis、
  spatial reasoning、offscreen HUD composition pass vocabulary を直接確認する
  console demo。WebGPU / Dawn / CUDA で共有する DTO path を見せつつ、
  自動実行では CPU fallback で決定論的に動作します。
- `AIKernel.Demo.Os` - `AIKernel.Providers.Standard` を消費し、CPU compute、
  process supervision、安全な scheduler example を示す standard OS provider demo。
- `AIKernel.Demo.CoreRuntime` - routing、capability registry、clock、VFS、Hosting、
  Kernel helper surface を扱う Core runtime demo。
- `AIKernel.Demo.Contracts` - public Contracts、DTO、Enums、execution HashChain DTO
  を data-only boundary object として示す demo。
- `AIKernel.Demo.Control` - deterministic governance execution を扱う Control / Bonsai
  emulator demo。
- `AIKernel.Demo.Providers` - ChatHistory、ChatOpenAI、CudaCompute、LocalLlm、
  MicrosoftAI、DynamicPipelineCompiler を dry-run で扱う公式 external Provider demo。
- `AIKernel.Demo.StandardProviders` - file system、logging、event bus、network metadata、
  profiler surface を扱う standard OS driver demo。
- `AIKernel.Demo.Tools` - instrumentation、canonical formatting、replay、inspector、ROM、
  export helper を扱う demo。
- `AIKernel.Demo.Cuda` - Windows native CUDA 13.0 dry-run demo。Windows 以外では
  deterministic skip を返します。
- `AIKernel.Demo.Providers.Mock` - contract test 用の deterministic mock Provider。
  chat/embedding capability declaration、fixed response、ProviderRouter behavior を確認します。
- `AIKernel.Demo.Vfs.Git` - Git repository を virtual file system として mount し、
  RAG MaterialContext separation を示す Git-backed VFS demo。
- `AIKernel.Demo.Pipelines` - Chat、RAG、Reasoning、Multi-step / Multi-model routing
  pipeline examples。
- `AIKernel.Demo.PDP` - Allow、Deny、Require-Review、cost limit、external-send guard、
  audit log の PDP visualization。
- `AIKernel.Demo.ReplayInspector` - ReplayLog loading、provider selection replay、
  PromptRules version comparison、ExecutionState diff の deterministic replay inspector。
- `AIKernel.Demo.Python` - 同じ contract semantics を Python で再現する教材デモ。
  DSL parsing、モナド風 pipeline、VFS snapshot、semantic delta、deterministic replay、
  Wasm GPU canonical teaching path を扱います。

## ドキュメント

- [Documentation index](docs/README-ja.md)
- [User Guide](docs/user-guide/index-ja.md)
- [Architecture](docs/architecture/index-ja.md)
- [Pipelines](docs/pipelines/index-ja.md)

## クイックスタート

まず Release build を行い、次に 0.1.3 の public package surface が利用できることを
最小 demo で確認します。以下のコマンドは外部 network、secret、model download、
native CUDA hardware を必要としません。

最初に触るべき demo: `AIKernel.Demo.CoreRuntime`

```powershell
dotnet build AIKernel.Demo.slnx -c Release
dotnet run --project src/AIKernel.Demo.CoreRuntime/AIKernel.Demo.CoreRuntime.csproj -c Release
dotnet run --project src/AIKernel.Demo.Contracts/AIKernel.Demo.Contracts.csproj -c Release
dotnet run --project src/AIKernel.Demo.StandardProviders/AIKernel.Demo.StandardProviders.csproj -c Release
```

共通 project property は `Directory.Build.props` に集約されています。

## Web API Demo

上記のReleaseビルド後、リポジトリのルートからホストを起動します。

```powershell
dotnet run --project src/AIKernel.Demo.WebApi/AIKernel.Demo.WebApi.csproj -c Release --no-build --no-launch-profile -- --urls http://127.0.0.1:5080
```

公開しているのは2つのGETルートです。各リクエストの応答は次のとおりです。

| リクエスト | ステータス | 動作 |
| --- | --- | --- |
| `GET /` | `302` | `/demo/pipeline`へリダイレクトします。 |
| `GET /demo/pipeline` | `200` | 下記の固定パイプライン要約をJSONで返します。 |
| `POST /v1/chat/completions` | `404` | 未実装です。 |

別のターミナルで要約を取得します。

```powershell
Invoke-RestMethod -Uri http://127.0.0.1:5080/demo/pipeline | ConvertTo-Json -Depth 5
```

```json
{
  "pipelineId": "demo.pipeline.default",
  "decision": 0,
  "contractAlignment": {
    "routingProviderId": "demo.mock",
    "routingModelId": "mock-fixed",
    "dslRootType": "Pipeline",
    "dslFirstStepName": "normalize"
  },
  "stepCount": 4,
  "replay": "steps=4; hash=demo-rep"
}
```

これは`DemoPipelineCatalog.CreateDefaultRun()`が生成する固定の教材データです。
`decision: 0`はサンプルの`DemoPolicyCode.Allow`を表し、要求ごとのポリシー評価、
プロバイダーへのルーティング、モデル推論は行いません。`replay`はJSON本文内のサンプル要約で、
ReplayLogのHTTPヘッダーは付与しません。OpenAI互換ゲートウェイはDM4で別途扱います。
ホストはCtrl+Cで停止します。

日英READMEの応答例とビルド済みホストの整合は、次のコマンドで確認できます。

```powershell
python tests/webapi_docs_smoke.py
```

Python標準ライブラリだけを使い、テスト専用ホストをループバックの空きポートで起動して、
検証後に停止します。上記のホストを別途起動しておく必要はありません。

## Demo Map の実行順

AIKernel 0.1.3 package family を、個別 sample ではなく OS-shaped runtime として
理解したい場合は、以下の順番で実行してください。

| Step | Demo | 利用者が理解できること |
| --- | --- | --- |
| 1 | `AIKernel.Demo.CoreRuntime` | routing、capability registration、VFS、clock、hosting、kernel helper surface のつながり。 |
| 2 | `AIKernel.Demo.Contracts` | DTO、enum、orchestration context、policy result、execution hash-chain が data-only boundary として扱われること。 |
| 3 | `AIKernel.Demo.Control` | Control / Bonsai surface による deterministic governance execution の形。 |
| 4 | `AIKernel.Demo.Providers` | 公式 extension Provider が descriptor、ID、invoker を公開しつつ live external call を行わない境界。 |
| 5 | `AIKernel.Demo.StandardProviders` | file system、logging、event bus、network metadata、profiler を OS driver として扱う方法。 |
| 6 | `AIKernel.Demo.Tools` | canonical formatting、inspection、replay、ROM、export helper による再現可能な診断。 |
| 7 | `AIKernel.Demo.Wasm` | browser / WASM runtime surface を process lifecycle、deterministic WebGPU fallback path、canonical GPU HUD / Aisthesis / spatial pass で検証する方法。 |
| 8 | `AIKernel.Demo.Gpu` | browser GPU hardware を要求せず、canonical GPU pass vocabulary を console demo から直接確認する方法。 |
| 9 | `AIKernel.Demo.Cuda` | Windows-native CUDA package contract を見せつつ、非 Windows では deterministic skip する設計。 |

console demo をまとめて実行する場合:

```powershell
dotnet run --project src/AIKernel.Demo.Control/AIKernel.Demo.Control.csproj -c Release
dotnet run --project src/AIKernel.Demo.Providers/AIKernel.Demo.Providers.csproj -c Release
dotnet run --project src/AIKernel.Demo.Tools/AIKernel.Demo.Tools.csproj -c Release
dotnet run --project src/AIKernel.Demo.Gpu/AIKernel.Demo.Gpu.csproj -c Release
dotnet run --project src/AIKernel.Demo.Cuda/AIKernel.Demo.Cuda.csproj -c Release
```

canonical GPU の実行可能ドキュメントを確認する場合:

```powershell
dotnet test tests/AIKernel.Demo.Tests/AIKernel.Demo.Tests.csproj -c Release --filter RunGpuCanonicalPipeline
```

validation test を実行する場合:

```powershell
dotnet test AIKernel.Demo.slnx -c Release --no-build
py -m pytest tests/AIKernel.Demo.Python.Tests
```

## CLI ツール

`AIKernel.Tools.CLI` は .NET tool package として公開されるため、in-process の
demo project から `PackageReference` で消費する対象ではありません。`aik` command
として install し、OS command surface を直接実行します。

```powershell
dotnet tool install -g AIKernel.Tools.CLI --version 0.1.3
aik runtime ping
aik system info
aik system vfs --vfs-root .
aik capabilities list
```

## Source Alignment

Demo は Core の design decision を意図的に反映します。Pipeline は TaskManager によって
決定論的に制御される DAG であり、Provider は交換可能な Capability を宣言し、LLM は
提案者で PDP が最終決定者です。Replay は同じ execution を再実行するために必要な
material を保存します。

0.1.3 release には `AIKernel.Demo.Contracts` と `AIKernel.Demo.Pipelines` の
contract-alignment smoke path が含まれます。Execution hash-chain data は
`AIKernel.Dtos.Execution.HashChain`、Routing data は
`AIKernel.Dtos.Routing.KernelProviderRoutingDecision`、DSL semantic IR は
`AIKernel.Dtos.Dsl` を通じて構築します。Demo code は AIKernel.NET contracts の
consumer であり、Core internal DSL / History runtime type には依存しません。

0.1.3 release では、`AIKernelPackageVersion` と Core、Control、Cuda、Providers、
Wasm、Tools の package version property は canonical な 0.1.3 package family を指します。
Demo は個別に package 公開する対象ではなく、release validation workspace として扱います。
GPU canonical demo path は、raw-framebuffer Aisthesis、`topos,route,threat,zoe` の
spatial matrix order、offscreen HUD composition を public DTO 経由で検証します。

## コントリビュータ向けガイドライン

Demo の変更は、AIKernel 共通の開発規律に従ってください。

- [AIKernel 開発ガイドライン](https://github.com/AIKernel-NET/AIKernel.NET/blob/dev/docs/guidelines/AIKERNEL_DEVELOPMENT_GUIDELINES-jp.md)
- [AIKernel Development Guidelines](https://github.com/AIKernel-NET/AIKernel.NET/blob/dev/docs/guidelines/AIKERNEL_DEVELOPMENT_GUIDELINES.md)

Demo は public contract の consumer に留め、internal runtime type へ依存せず、
deterministic replay example を維持し、local validation で使用する package
version assumption を明記してください。

## ライセンス

Apache License 2.0.
