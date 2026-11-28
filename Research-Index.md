# Research and feasibility program

Status: Proposed research plan. No experiments have been executed.

## Reading program

Study the original implementations and official documentation. The following are starting points, not evidence that a candidate meets Blackwall's requirements.

- Lua: [reference manual](https://www.lua.org/manual/5.4/manual.html) — embedding, data model, garbage collection.
- Luau: [documentation](https://luau.org/) — static analysis, execution and sandboxing.
- AngelScript: [documentation](https://www.angelcode.com/angelscript/sdk/docs/manual/doc_overview.html) — typed native registration and execution contexts.
- Wren: [embedding](https://wren.io/embedding/) — slots, handles and host interaction.
- REDscript: [compiler repository](https://github.com/jac3km4/redscript) — historical inspiration, not a dependency.
- LLVM: [language reference](https://llvm.org/docs/LangRef.html) — native lowering semantics.
- Wasmtime: [documentation](https://docs.wasmtime.dev/) — portable guest execution and host APIs.
- WebAssembly: [component model](https://component-model.bytecodealliance.org/) — interface contracts and resources.

Record source versions, exact references, limitations and applicability in each research report.

## Proposed experiments

| ID | Research question | Evidence required |
| --- | --- | --- |
| BW-R001 | Minimal static type model | Accepted and rejected example programs; rules for conversions, initialization and failure |
| BW-R002 | Validate selected Rust implementation stack | Build, diagnostic, distribution and FFI experiments; revisit alternatives if constraints are not met |
| BW-R003 | Stack VM | Small equivalent programs; correctness, dispatch costs and code complexity |
| BW-R004 | Register VM | Same workloads and measures as BW-R003 |
| BW-R005 | WebAssembly backend | Equivalent workload, footprint, host-call latency and interruption behavior |
| BW-R006 | Memory strategy | Allocation stress, cycles, latency, leaks and resource cleanup |
| BW-R007 | Native call boundary | ABI compatibility, marshaling and callback failure handling |
| BW-R008 | Foreign handles | Lifetime invalidation, stale-handle rejection and shutdown |
| BW-R009 | Execution control | Instruction/time limits, allocation budgets and blocking host-call limitations |
| BW-R010 | Host callback reentrancy | Nested calls, failure propagation and deterministic cleanup |
| BW-R011 | Independent reference host | Unrelated native application running the same core language |
| BW-R012 | Distribution | Clean machine execution and cross-platform toolchain evaluation |

The initial execution selection and shared comparison protocol are documented in [execution model research](https://github.com/m1nsook/Blackwall/wiki/Research-Execution-Model). No benchmark has yet been performed.

The initial type-system selection is in [ADR-0005](https://github.com/m1nsook/Blackwall/wiki/ADR-0005-Type-System), with planned positive and negative conformance cases in the [initial language slice](https://github.com/m1nsook/Blackwall/wiki/Specification-Initial-Language).

The memory strategy and its staged validation protocol are documented in [ADR-0006](https://github.com/m1nsook/Blackwall/wiki/ADR-0006-Memory-Management) and [memory management research](https://github.com/m1nsook/Blackwall/wiki/Research-Memory-Management).

The remaining initial architecture is grouped in [foundation decisions](https://github.com/m1nsook/Blackwall/wiki/ADR-0007-0013-Foundation). The active [M0 implementation contract](https://github.com/m1nsook/Blackwall/wiki/Implementation-First-Executable) defines the first shared correctness gates. Experiments remain outstanding.

## Method

Start with comparable workloads and define thresholds before running benchmarks. Record source revision, platform, toolchain, command, test data, results and limitations. Use negative tests, conformance tests and fuzzing when applicable. Compare implementation complexity and maintenance burden as well as performance.

Separate speculative proposals, documented external capabilities, observed experiment results and accepted decisions. Do not claim secure isolation merely because a VM or static type checker exists.

The first research priority is language requirements and the executable vertical slice. Implementation choices should follow the requirements, not precede them.

---

[Edit source in the repository](https://github.com/m1nsook/Blackwall/blob/main/docs/research/README.md)
