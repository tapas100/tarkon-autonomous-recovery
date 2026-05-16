# tarkon-autonomous-recovery

The **Autonomous Recovery** service detects failures, degradations, and anomalies across the Tarkon platform and automatically applies recovery actions — without human intervention — within defined safety boundaries.

---

## Responsibilities

- Consume failure signals from `tarkon-root-cause-analysis-engine` and `tarkon-observability`
- Classify failures by severity, blast radius, and recovery strategy
- Execute automated recovery actions: restart, reroute, rollback, degrade gracefully
- Apply circuit breakers and bulkheads autonomously
- Escalate to human operators when actions exceed safety thresholds
- Log all recovery actions with audit trail
- Learn from recovery outcomes to improve future actions

---

## Tech Stack

| Layer         | Technology                          |
|---------------|-------------------------------------|
| Language      | Python 3.12                         |
| Framework     | FastAPI                             |
| Decision      | Rule engine + LLM (for novel cases) |
| Kubernetes    | kubernetes Python client            |
| Events        | Kafka (failure event consumption)   |
| Storage       | PostgreSQL (action log)             |
| Testing       | pytest                              |

---

## Project Structure

```
src/
  __init__.py
  api.py
  config.py
  detectors/
    __init__.py
    anomaly_detector.py
    failure_classifier.py
    blast_radius.py
  actions/
    __init__.py
    restart_action.py
    reroute_action.py
    rollback_action.py
    graceful_degrade.py
    escalation.py
  decision/
    __init__.py
    rule_engine.py
    llm_advisor.py
    safety_guard.py
  consumers/
    __init__.py
    kafka_consumer.py
  audit/
    __init__.py
    action_logger.py
  models/
    __init__.py
    failure_event.py
    recovery_action.py
    audit_record.py
  utils/
    __init__.py
tests/
  test_classifier.py
  test_rule_engine.py
  test_actions.py
docs/
Dockerfile
```

---

## Quick Start

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn src.api:app --reload --port 9022
```

---

## License

MIT
