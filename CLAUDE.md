# CLAUDE.md – Swarm Entwicklungshandbuch

## Projektbeschreibung
Swarm ist ein leichtgewichtiges, zustandsloses Multi-Agent-Orchestrierungsframework.
Ursprünglich von OpenAI (experimentell), wird es hier als eigenständiges Projekt weiterentwickelt.
Python 3.10+ erforderlich.

## Tech-Stack
- **LLM-Provider**: Claude (Anthropic), Grok (xAI), Gemini (Google), Perplexity
- **KEIN OpenAI** – Das Projekt nutzt die OpenAI-Python-SDK als Client-Interface,
  aber das Default-Modell ist `claude-sonnet-4-6`, nicht `gpt-4o`
- **Zahlungen**: Stripe, Revolut (separate Projekte, nicht in diesem Repo)
- **Automatisierung**: n8n (separates Projekt, nicht in diesem Repo)

## Installation & Build
```bash
pip install -e .            # Paket im Editable-Modus installieren
pip install -e ".[dev]"     # Mit Dev-Dependencies (pytest, pre-commit, instructor)
pre-commit install          # Pre-Commit-Hooks aktivieren (nach dem Klonen)
```

## Tests ausführen
```bash
pytest                      # Alle Tests
pytest tests/test_core.py   # Nur Core-Tests
pytest -v                   # Ausführliche Ausgabe
```

### Test-Konventionen
- Tests nutzen `MockOpenAIClient` aus `tests/mock_client.py` – KEINE echten API-Aufrufe in Tests
- Testdateien: `tests/test_*.py`, Funktionen: `test_*`
- Bei neuen Features IMMER einen Test mitliefern
- Mock-Pattern folgen, das in `tests/test_core.py` etabliert ist

## Code-Stil
- **Formatter**: autopep8 (max. Zeilenlänge: 120, aggressive Level 3)
- **Linter**: flake8 (max. Zeilenlänge: 120)
- **Pre-Commit-Hooks**: autopep8 + flake8 sind konfiguriert
- **Sprache im Code**: Englisch (Variablen, Funktionen, Docstrings)
- **Sprache in Docs/Commits**: Deutsch erlaubt
- **Commit-Format**: Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`)

## Architektur

### Kernmodule
| Datei | Zweck |
|---|---|
| `swarm/core.py` | `Swarm`-Klasse mit `run()` und `run_and_stream()` |
| `swarm/types.py` | Pydantic-Modelle: `Agent`, `Response`, `Result` |
| `swarm/util.py` | Hilfsfunktionen: `debug_print`, `function_to_json`, `merge_chunk` |
| `swarm/repl/` | Interaktives REPL-Modul |
| `tests/` | pytest-Tests mit `MockOpenAIClient` |
| `examples/` | 9 Beispielimplementierungen (basic, airline, weather, etc.) |

### Wichtige Patterns
- Agents definieren: `Agent(name, model, instructions, functions)`
- Default-Modell: `claude-sonnet-4-6` (in `swarm/types.py` konfiguriert)
- Shared State über `context_variables` Parameter in Agent-Funktionen
- Agent-Handoff: Funktion gibt `Agent`-Instanz zurück
- `function_to_json()` konvertiert Python-Funktionen zu Tool-Definitionen

### Neuen Agent erstellen (Checkliste)
1. Agent-Funktionen als normale Python-Funktionen schreiben
2. Typ-Annotationen für alle Parameter (wird für Tool-Schema genutzt)
3. Docstring als Funktionsbeschreibung (wird dem LLM gezeigt)
4. `context_variables: dict` als Parameter wenn Shared State benötigt wird
5. Agent-Instanz erstellen mit `Agent(name=..., functions=[...])`
6. Test schreiben mit `MockOpenAIClient`

## Bekannte Code-Schulden (NICHT ohne Absprache ändern)
- `context_variables: dict = {}` in `run()` und `run_and_stream()` – Mutable Default Argument
  (wird durch `copy.deepcopy()` in Zeile 150/253 abgefangen, aber Pattern ist nicht ideal)
- `max_turns: int = float("inf")` – Typ-Annotation sagt `int`, Wert ist `float`
- OpenAI-SDK wird als Client-Interface beibehalten (Kompatibilitätsgründe)

## Verbotene Muster
- KEINE neuen Dependencies ohne Absprache hinzufügen
- KEINE `print()`-Aufrufe – immer `debug_print()` aus `swarm/util.py` nutzen
- KEINE hartcodierten API-Keys oder Secrets im Code
- KEINE Änderungen an `swarm/types.py` ohne die Auswirkungen auf alle Examples zu prüfen
- KEIN `gpt-4o` oder andere OpenAI-Modellnamen als Default verwenden
- KEINE übermäßigen Abstraktionen – lieber 3 ähnliche Zeilen als eine vorzeitige Abstraktion

## Umgebungsvariablen
- `ANTHROPIC_API_KEY` – API-Key für Claude (Anthropic) – **erforderlich**
- Die OpenAI-SDK wird als Client-Interface genutzt, der Key wird aber für Anthropic-Modelle verwendet
- KEINE API-Keys im Code hardcoden – immer über Umgebungsvariablen laden

## Dependencies
- **Runtime**: openai (>=1.33.0), numpy, requests, tqdm
- **Dev**: pytest, pre-commit, instructor
