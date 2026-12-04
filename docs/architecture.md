# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `lesson_credit_allocation_workbench/server.py` | LA-01 | Loopback entry point and static resource allowlist. |
| `lesson_credit_allocation_workbench/contracts.py` | LA-01 | Define lesson and credit pack inputs. |
| `lesson_credit_allocation_workbench/network.py` | LA-02 | Build the exact credit matching network. |
| `lesson_credit_allocation_workbench/allocation.py` | LA-03 | Prove coverage and earliest expiry score. |
| `lesson_credit_allocation_workbench/oracle.py` | LA-04 | Compare every small eligible assignment. |
| `lesson_credit_allocation_workbench/browser.py` | LA-05 | Build lesson and pack review screens. |
| `lesson_credit_allocation_workbench/verification.py` | LA-06 | Connect offline credit replay and export. |

The input module freezes data shapes used by the engine. Tests compute expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
