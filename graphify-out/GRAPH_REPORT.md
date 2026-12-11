# Graph Report - trading-research-control-plane  (2026-12-11)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 1101 nodes · 1934 edges · 72 communities (54 shown, 18 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 164 edges (avg confidence: 0.89)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `383bf2ad`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17
- Community 18
- Community 19
- Community 20
- Community 21
- Community 23
- Community 24
- Community 25
- Community 26
- Community 27
- Community 28
- Community 29
- Community 30
- Community 31
- Community 32
- Community 33
- Community 34
- Community 35
- Community 36
- Community 37
- Community 38
- Community 39
- Community 40
- Community 42
- Community 43
- Community 45
- Community 46
- Community 47
- Community 48
- Community 50
- Community 51
- Community 52
- Community 53
- Community 54
- Community 55
- Community 56
- Community 57
- Community 58
- Community 59
- Community 60
- Community 61
- Community 62
- Community 63
- Community 64
- Community 65
- Community 66
- Community 67

## God Nodes (most connected - your core abstractions)
1. `CustomTradingViewMCPBackend` - 71 edges
2. `PythonPy2PineBackend` - 39 edges
3. `OfficialTradingViewBackend` - 35 edges
4. `ResearchPipeline` - 35 edges
5. `ResearchSafety` - 32 edges
6. `CapabilityRegistry` - 30 edges
7. `ProofLadder` - 30 edges
8. `MCPClient` - 28 edges
9. `TVCallResult` - 26 edges
10. `ProofHarness` - 26 edges

## Surprising Connections (you probably didn't know these)
- `ParityTestRunner` --uses--> `CustomTradingViewMCPBackend`  [INFERRED]
  scripts/run_parity.py → control_plane/backends/custom_tradingview_mcp.py
- `ProofHarness` --uses--> `CustomTradingViewMCPBackend`  [INFERRED]
  scripts/run_proofs.py → control_plane/backends/custom_tradingview_mcp.py
- `ProofLadder` --uses--> `MCPClient`  [INFERRED]
  scripts/run_proof_ladder.py → control_plane/backends/mcp_client.py
- `test_windows_hidden_spawn()` --calls--> `MCPClient`  [EXTRACTED]
  tests/test_mcp_hidden_spawn_candidate.py → control_plane/backends/mcp_client.py
- `ProofHarness` --uses--> `OfficialTradingViewBackend`  [INFERRED]
  scripts/run_proofs.py → control_plane/backends/official_tradingview.py

## Import Cycles
- None detected.

## Communities (72 total, 18 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.06
Nodes (14): create_custom_tv_mcp_backend(), CustomTradingViewMCPBackend, PineCompileResult, StrategyTesterResult, TVCallResult, ExecutionAttestation, tv_mutation_requires_readback(), test_backend_and_client_keep_same_cdp_identity() (+6 more)

### Community 1 - "Community 1"
Cohesion: 0.07
Nodes (22): MCPToolResult, _collect_numeric(), evaluate_all(), extract_trade_count(), extract_trade_rows(), full_pipeline_requires_real_tv_execution(), InvariantViolation, is_request_echo() (+14 more)

### Community 2 - "Community 2"
Cohesion: 0.07
Nodes (9): BacktestResult, create_pipeline(), ParityResult, PipelineResult, ResearchPipeline, main(), TestParityResult, TestPipelineResult (+1 more)

### Community 3 - "Community 3"
Cohesion: 0.08
Nodes (6): create_safety(), DatasetInfo, ResearchSafety, SafetyCheck, TestDatasetInfo, TestResearchSafety

### Community 4 - "Community 4"
Cohesion: 0.06
Nodes (10): AlertResult, create_official_tv_backend(), FundamentalsResult, MarketDataResult, NewsResult, OfficialTradingViewBackend, OfficialTVTransport, SymbolInfoResult (+2 more)

### Community 5 - "Community 5"
Cohesion: 0.08
Nodes (4): Capability, CapabilityRegistry, create_registry(), TestCapabilityRegistry

### Community 6 - "Community 6"
Cohesion: 0.10
Nodes (6): __getattr__(), create_observability(), EventType, LogLevel, ObservabilityLogger, StructuredLogEntry

### Community 8 - "Community 8"
Cohesion: 0.09
Nodes (3): create_provenance(), ExperimentProvenance, ExperimentRecord

### Community 9 - "Community 9"
Cohesion: 0.07
Nodes (28): ALERTS: NOT_AVAILABLE, Backend Capabilities, Capability Proofs, Conclusion, Custom TradingView MCP (30 functions), Final Capability Report, FULL_FAST_SEARCH_TV_VALIDATION_LOOP: NOT_TESTABLE_SAFELY, FUNDAMENTALS: NOT_AVAILABLE (+20 more)

### Community 13 - "Community 13"
Cohesion: 0.13
Nodes (3): create_mcp_client(), MCPClient, test_client_target_identity_and_endpoint_use_configured_cdp()

### Community 14 - "Community 14"
Cohesion: 0.09
Nodes (21): Autonomous Research Gaps, Conclusion, Current Status: NOT Autonomous, Gap 10: Safety Enforcement, Gap 1: Hypothesis Generation, Gap 2: Strategy Synthesis, Gap 3: Candidate Selection, Gap 4: Adaptive Experiment Design (+13 more)

### Community 15 - "Community 15"
Cohesion: 0.09
Nodes (21): Configuration, Error Handling, Observability, Overview, Parallel Research Architecture, Performance Targets, Pipeline Stages, Research Pipeline (+13 more)

### Community 16 - "Community 16"
Cohesion: 0.13
Nodes (5): ParityClassification, PipelineStage, TestParityClassification, TestParityTolerances, TestPipelineStages

### Community 17 - "Community 17"
Cohesion: 0.11
Nodes (18): Acceptance Criteria, Comparison Metrics & Tolerances, Conclusion, Deterministic Strategy Fixtures, Discrepancy Classifications, Fixture 1: SMA Crossover, Fixture 2: RSI Mean Reversion, Fixture 3: ATR Breakout (+10 more)

### Community 18 - "Community 18"
Cohesion: 0.12
Nodes (3): ControlDiscoveryTests, ControlNegativeTests, functions()

### Community 19 - "Community 19"
Cohesion: 0.18
Nodes (3): create_python_backend(), PythonPy2PineBackend, TestPythonPy2PineBackend

### Community 20 - "Community 20"
Cohesion: 0.11
Nodes (17): Chart Control Tools (8 tools), Configuration, Custom TradingView MCP, Health & Diagnostics (1 tool), High-Level Workflows, Indicator Deployment Cycle, Lab Tools (5 tools) — Popup-Safe, Location (+9 more)

### Community 21 - "Community 21"
Cohesion: 0.11
Nodes (18): minimum, type, minLength, type, minItems, type, minLength, type (+10 more)

### Community 23 - "Community 23"
Cohesion: 0.15
Nodes (9): wrapped_strategy(), Chart Control, Cross-Backend Capability Mapping, Research Data, Strategy Execution, 2.1 control_plane/backends/custom_tradingview_mcp.py, 2.2 control_plane/backends/official_tradingview.py, 2.3 control_plane/backends/python_py2pine.py (+1 more)

### Community 24 - "Community 24"
Cohesion: 0.12
Nodes (16): 10. Recommendations, 1. File Structure, 3. Capability Registry (`control_plane/registry.py`), 4.1 proofs/FINAL_CAPABILITY_REPORT.md, 4.2 proofs/PYTHON_TV_PARITY_REPORT.md, 4. Proof Reports, 5. Test Files, 6. Scripts (+8 more)

### Community 25 - "Community 25"
Cohesion: 0.12
Nodes (15): 1. Python / py2pine (Primary: Fast Research), 2. Custom TradingView MCP (Primary: Pine/TV Validation), 3. Official TradingView MCP/API (Primary: Data/Research), Architecture, Capability Registry (`control_plane/registry.py`), Control Plane Components, Data Flow Summary, Experiment Provenance (`control_plane/provenance.py`) (+7 more)

### Community 26 - "Community 26"
Cohesion: 0.16
Nodes (16): items, items, minItems, type, items, minItems, type, minLength (+8 more)

### Community 27 - "Community 27"
Cohesion: 0.18
Nodes (3): github(), Page, post()

### Community 28 - "Community 28"
Cohesion: 0.12
Nodes (15): Architecture, Cost Model, Data Format, Deterministic Test Suite, Execution Model (TV-Parity), Indicators (30+), Integration, Location (+7 more)

### Community 29 - "Community 29"
Cohesion: 0.12
Nodes (15): Access Control, API Key Security, Audit Trail, Compliance, Data Security, .env.example, .gitignore, Incident Response (+7 more)

### Community 30 - "Community 30"
Cohesion: 0.19
Nodes (4): DatasetSplit, SafetyViolation, TestDatasetSplit, TestSafetyViolations

### Community 31 - "Community 31"
Cohesion: 0.13
Nodes (14): Alerts, Authentication, Current Fallback Implementation, Environment Variables, Fundamentals, Integration Points, Market Data, News & Economic (+6 more)

### Community 32 - "Community 32"
Cohesion: 0.13
Nodes (14): Acceptance Criteria, Comparison Metrics, Deterministic Strategy Fixtures, Discrepancy Classifications, Fixture 1: SMA Crossover, Fixture 2: RSI Mean Reversion, Fixture 3: ATR Breakout, Known Sources of Discrepancy (+6 more)

### Community 34 - "Community 34"
Cohesion: 0.21
Nodes (4): CapabilityClassification, discover_pine_control(), cross_project(), pine_control_session_route()

### Community 35 - "Community 35"
Cohesion: 0.15
Nodes (13): type, type, const, properties, AFTER_STATE, BEFORE_STATE, NEXT_ACTION_REQUEST, REMAINING_BLOCKER (+5 more)

### Community 36 - "Community 36"
Cohesion: 0.17
Nodes (12): additionalProperties, properties, required, type, pattern, type, BASELINE, HEAD (+4 more)

### Community 37 - "Community 37"
Cohesion: 0.17
Nodes (11): Architecture, Backend Capabilities, Custom TradingView MCP (PRIMARY: Pine/TV Validation), Official TradingView MCP/API (PRIMARY: Data/Research), Provenance & Observability, Python / py2pine (PRIMARY: Fast Research), Quick Start, Repository Structure (+3 more)

### Community 38 - "Community 38"
Cohesion: 0.18
Nodes (11): minimum, type, minimum, type, additionalProperties, properties, required, type (+3 more)

### Community 39 - "Community 39"
Cohesion: 0.22
Nodes (5): Backend Capabilities, Custom TradingView MCP (Pine/TV Validation), Market Data Access, Official TradingView API (Data/Research), Python / py2pine (Fast Research)

### Community 40 - "Community 40"
Cohesion: 0.20
Nodes (10): items, type, items, type, items, type, type, COMMANDS/TOOLS_USED (+2 more)

### Community 42 - "Community 42"
Cohesion: 0.22
Nodes (3): test_nonwindows_contract_unchanged(), test_stop_only_owns_assigned_child(), test_windows_hidden_spawn()

### Community 45 - "Community 45"
Cohesion: 0.29
Nodes (6): additionalProperties, description, required, $schema, title, type

### Community 46 - "Community 46"
Cohesion: 0.29
Nodes (7): type, properties, type, EVIDENCE, NAME, STATUS, enum

### Community 47 - "Community 47"
Cohesion: 0.29
Nodes (6): additionalProperties, description, required, $schema, title, type

### Community 48 - "Community 48"
Cohesion: 0.29
Nodes (6): Authority, Company Control v1 alignment — directive 5962898559, Continuation — mandatory explicit request, Mission split, Pine governance / worker entry, Settled evidence / protected baseline

### Community 50 - "Community 50"
Cohesion: 0.33
Nodes (5): Capability Matrix, Classification Legend, Overview, Routing Priority, Summary Statistics

### Community 51 - "Community 51"
Cohesion: 0.33
Nodes (5): Files, Format, Note, Test Data, Usage

### Community 53 - "Community 53"
Cohesion: 0.40
Nodes (5): additionalProperties, required, TEST_RESULTS, items, type

### Community 54 - "Community 54"
Cohesion: 0.50
Nodes (4): items, minItems, type, ALLOWED_SURFACE

### Community 55 - "Community 55"
Cohesion: 0.50
Nodes (3): Canonical consolidation — packet 5961894438, Company Control v1 alignment — directive 5962898559, Worker start — read only this and the named inputs

### Community 56 - "Community 56"
Cohesion: 0.67
Nodes (3): items, type, FILES_CHANGED

### Community 57 - "Community 57"
Cohesion: 0.67
Nodes (3): RESPONDS_TO, minimum, type

### Community 58 - "Community 58"
Cohesion: 0.67
Nodes (3): UNEXPECTED_FINDINGS, items, type

### Community 59 - "Community 59"
Cohesion: 0.67
Nodes (3): minLength, type, ESCALATION_RULE

### Community 60 - "Community 60"
Cohesion: 0.67
Nodes (3): minLength, type, KEEP_RULE

### Community 61 - "Community 61"
Cohesion: 0.67
Nodes (3): REQUIRED_EVIDENCE, minItems, type

### Community 62 - "Community 62"
Cohesion: 0.67
Nodes (3): STOP_CONDITION, description, type

### Community 63 - "Community 63"
Cohesion: 0.67
Nodes (3): SUCCESS_THRESHOLD, minLength, type

### Community 64 - "Community 64"
Cohesion: 0.67
Nodes (3): TASK_ID, minLength, type

## Knowledge Gaps
- **18 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `CustomTradingViewMCPBackend` connect `Community 0` to `Community 1`, `Community 2`, `Community 34`, `Community 5`, `Community 6`, `Community 8`, `Community 41`, `Community 10`, `Community 11`, `Community 43`, `Community 13`, `Community 16`, `Community 19`?**
  _High betweenness centrality (0.101) - this node is a cross-community bridge._
- **Are the 9 inferred relationships involving `CustomTradingViewMCPBackend` (e.g. with `MCPClient` and `MCPToolInfo`) actually correct?**
  _`CustomTradingViewMCPBackend` has 9 INFERRED edges - model-reasoned connections that need verification._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.055176890619928594 - nodes in this community are weakly interconnected._
- **Why does `PythonPy2PineBackend` connect `Community 19` to `Community 33`, `Community 2`, `Community 34`, `Community 5`, `Community 6`, `Community 39`, `Community 8`, `Community 41`, `Community 10`, `Community 11`, `Community 44`, `Community 43`, `Community 16`, `Community 52`, `Community 23`?**
  _High betweenness centrality (0.064) - this node is a cross-community bridge._
- **Are the 6 inferred relationships involving `PythonPy2PineBackend` (e.g. with `__getattr__()` and `ResearchPipeline`) actually correct?**
  _`PythonPy2PineBackend` has 6 INFERRED edges - model-reasoned connections that need verification._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.06848357791754019 - nodes in this community are weakly interconnected._
- **Why does `ResearchPipeline` connect `Community 2` to `Community 0`, `Community 3`, `Community 4`, `Community 6`, `Community 8`, `Community 41`, `Community 11`, `Community 16`, `Community 19`?**
  _High betweenness centrality (0.059) - this node is a cross-community bridge._