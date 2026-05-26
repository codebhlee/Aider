# C# & .NET Development Conventions

## 1. General Principles
- **YAGNI & Minimalism**: Do not over-engineer. Write the minimal amount of clean, readable code necessary to satisfy requirements.
- **Modern .NET**: Target and leverage .NET 8/9 features and modern idioms.
- **Performance First**: Optimize backend infrastructure paths for high performance and low latency.

## 2. Language & Syntax Styles
- **Brace Positioning**: Always place opening braces (`{`) on a new line (Allman style). Do not keep them on the same line as the statement.
- **File-scoped Namespaces**: Always use file-scoped namespaces (e.g., `namespace MyNamespace;`).
- **Primary Constructors**: Prefer primary constructors for classes, structs, and records where applicable.
- **Modern Syntax**: Use collection expressions (`[1, 2, 3]`), target-typed new expressions, and advanced pattern matching (`switch` expressions).
- **Implicit Typing**: Use `var` when the type is explicitly obvious from the right-hand side (e.g., `var list = new List<string>();`). Use explicit types when it enhances readability or intent.

## 3. Memory & Performance Optimization (Hot Paths)
- **Zero-Allocation**: Actively minimize heap allocations on performance-critical hot paths.
- **Lazy Evaluation & Deferred Execution**: Prefer deferred execution using `yield return` to stream data and avoid premature collection materialization (e.g., unnecessary `.ToList()` or `.ToArray()`). 
- **State Machine Allocation Caution**: Note that while lazy evaluation (`IEnumerable`) saves memory bandwidth, it allocates compiler-generated state machines. On ultra-hot paths, fallback to array/span-based iteration if closure/state machine allocations cause GC pressure.
- **Spans & Memory**: Utilize `Span<T>`, `ReadOnlySpan<T>`, and `Memory<T>` to avoid unnecessary slicing and copying.
- **Asynchronous Optimization**: Prefer `ValueTask` or `ValueTask<T>` for async methods that are expected to complete synchronously in high-frequency scenarios.
- **Streaming**: Use `IAsyncEnumerable<T>` for asynchronous data streaming to optimize memory footprint.
- **LINQ Avoidance**: Avoid heavy LINQ operations inside high-frequency loops or hot paths; fallback to optimized `for`/`foreach` or Span-based operations.

## 4. Concurrency & Async Programming
- **Async/Await**: Avoid blocking calls like `.Result` or `.Wait()`. Use proper async/await propagation.
- **Cancellation**: Always propagate `CancellationToken` to all asynchronous operations that support it.

## 5. Error Handling & Logging
- **Control Flow**: Do not use exceptions for predictable control flow. Use result patterns or explicit error states instead.
- **High-Performance Logging**: Use structured logging. For high-frequency logs, use source-generated logging via `LoggerMessageAttribute`.

## 6. Aider Specific Instructions
- **Minimal Edits**: Modify only the code necessary to fulfill the request. Avoid rewriting or refactoring surrounding code unless explicitly instructed.
- **Preserve Idioms**: Adhere strictly to the existing architecture, naming conventions, and patterns present in the codebase.
- **Zero Boilerplate**: Do not generate unnecessary boilerplate code or redundant comments.