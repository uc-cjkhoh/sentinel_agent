---
components: []
---
# Phase 2: Zabbix to email

All tasks `[testbed]` on branch `phase-2-zabbix-to-email`, except `[KB]` steps. Before Task 2.2 run
`uv add fastapi uvicorn httpx`. Rules for every task: [index.md](index.md#rules-for-every-task).

### Task 2.1: Event contracts

**Files:** Create `src/sentinel/receiver/__init__.py`, `src/sentinel/receiver/schemas.py`; test
`tests/unit/test_schemas.py`, fixtures `tests/fixtures/zabbix_problem.json`, `tests/fixtures/zabbix_recovery.json`.

**Interfaces (provides):**
- `class Severity(IntEnum)`: `NOT_CLASSIFIED=0, INFORMATION=1, WARNING=2, AVERAGE=3, HIGH=4, DISASTER=5`;
  `Severity.parse(value: str | int) -> Severity` accepts Zabbix names case-insensitively ("Not classified",
  "high") or 0-5.
- `class ZabbixEvent(BaseModel)`: `event_id: str` (digits only), `problem_event_id: str | None` (digits; required
  when `event_value == 0`), `event_value: Literal[0, 1]`, `trigger_id: str` (digits), `severity: Severity`,
  `host: str` (max 255), `trigger_name: str` (max 512), `item_value: str` (max 1024), `event_time: AwareDatetime`
  (normalised to UTC), `event_url: HttpUrl | None`. `model_config = ConfigDict(extra="ignore")`.
- `class GenericEvent(BaseModel)`: `source: str` (`^[a-z0-9_-]{1,32}$`), `source_event_id: str` (max 255),
  `status: Literal["problem", "recovery"]`, `severity: Severity`, `subject: str` (255), `detail: str` (4000),
  `occurred_at: AwareDatetime`.
- `def dedup_key(event: ZabbixEvent | GenericEvent) -> str`: `zabbix:<event_id>:<event_value>` or
  `<source>:<source_event_id>:<status>`.

- [ ] **Step 1: failing tests:**
```python
def test_problem_fixture_parses_and_keys():
    ev = ZabbixEvent.model_validate(load("zabbix_problem.json"))
    assert ev.severity is Severity.HIGH and dedup_key(ev) == f"zabbix:{ev.event_id}:1"

def test_unresolved_macro_is_rejected():
    with pytest.raises(ValidationError, match="event_id"):
        ZabbixEvent.model_validate({**load("zabbix_problem.json"), "event_id": "{EVENT.ID}"})

def test_naive_timestamp_is_rejected():
    with pytest.raises(ValidationError, match="event_time"):
        ZabbixEvent.model_validate({**load("zabbix_problem.json"), "event_time": "2026-12-15T10:00:00"})

def test_time_is_stored_in_utc():
    ev = ZabbixEvent.model_validate({**load("zabbix_problem.json"), "event_time": "2026-12-15T18:00:00+08:00"})
    assert ev.event_time == datetime(2026, 12, 15, 10, 0, tzinfo=UTC)

def test_recovery_needs_problem_event_id():
    with pytest.raises(ValidationError):
        ZabbixEvent.model_validate({**load("zabbix_recovery.json"), "problem_event_id": None})
```
  Also `test_severity_parse_names_and_numbers`, `test_unknown_severity_rejected`,
  `test_oversized_host_rejected`, `test_generic_event_key`.
- [ ] **Step 2:** run. Expected: FAIL. **Step 3:** implement. **Step 4:** run. Expected: PASS.
- [ ] **Step 5:** commit `feat: event contracts and dedup keys`.

### Task 2.2: Receiver

**Files:** Create `receiver/app.py`, `receiver/auth.py`, `receiver/routes_events.py`,
`receiver/routes_health.py`; modify `cli.py` (command `receiver --host --port`, default `0.0.0.0:8080`, runs
uvicorn); modify `compose.yaml` **(H)**: service `receiver` (profile `core`, port `8080`); test
`tests/integration/test_receiver.py`.

**Interfaces:** Uses `enqueue`, `stats` (Task 1.5), schemas (2.1). Provides
`def create_app(settings: Settings, engine: Engine) -> FastAPI`. Routes: `POST /webhooks/zabbix` (token
`zabbix_token`), `POST /events` (token `events_token`), header `X-Sentinel-Token`, compared with
`hmac.compare_digest`; queue `zabbix_event` / `generic_event` on lane `alerts`; `GET /healthz`
(`{"status":"ok"}` when the database answers, else 503); `GET /healthz/queue` (`QueueStats` as JSON).
Bodies over `body_limit_bytes` get 413 before parsing.

- [ ] **Step 1: failing tests** (FastAPI `TestClient`): `test_new_event_returns_202_and_one_job`,
  `test_duplicate_returns_200_same_job_id`, `test_wrong_token_401`, `test_missing_token_401`,
  `test_events_token_not_accepted_on_zabbix_route`, `test_invalid_body_422_names_field`,
  `test_oversized_body_413`, `test_healthz_ok`, `test_healthz_503_when_db_down` (engine pointed at a closed
  port), `test_queue_stats_shape`.
- [ ] **Step 2:** run. Expected: FAIL. **Step 3:** implement. **Step 4:** run. Expected: PASS.
- [ ] **Step 5:** `docker compose --profile core up -d --build receiver`; `curl -s localhost:8080/healthz`.
  Expected: `{"status":"ok"}`. Commit `feat: receiver`.

### Task 2.3: Storm guard and flapping rules

**Files:** Create `src/sentinel/incidents/__init__.py`, `incidents/storm_guard.py`; test `tests/unit/test_storm_guard.py`.

**Interfaces (provides):**
- `def notify_decision(sent_in_window: int, limit: int) -> Literal["send", "hold"]` ("hold" when
  `sent_in_window >= limit`)
- `def should_reopen(last_resolved_at: datetime | None, now: datetime, window_s: int) -> bool`
- `def window_end(first_held_at: datetime, window_s: int) -> datetime`

- [ ] **Step 1: failing tests:** `test_tenth_sends_eleventh_holds` (`notify_decision(9,10)=="send"`,
  `notify_decision(10,10)=="hold"`); `test_reopen_inside_window` (resolved 299 s ago: True; 301 s: False;
  None: False); `test_window_end`.
- [ ] **Steps 2-4:** fail, implement, pass. **Step 5:** commit `feat: storm guard and flapping rules`.

### Task 2.4: Incidents and event handlers

**Files:** Create `incidents/repository.py`, `handlers/__init__.py`, `handlers/zabbix_event.py`,
`handlers/generic_event.py`; test `tests/integration/test_event_handlers.py`.

**Interfaces:** Uses 1.5, 2.1, 2.3. Provides `@dataclass Incident` (columns of `incidents`),
`incidents.repository`: `get_by_source_key(conn, key) -> Incident | None`,
`latest_by_trigger_key(conn, key) -> Incident | None`, `open_incident(conn, ...) -> Incident`,
`reopen(conn, incident_id) -> None`, `resolve(conn, incident_id, at: datetime) -> None`.
`@dataclass HandlerContext(conn: Connection, settings: Settings, http: httpx.Client, mailer: Callable[[EmailMessage], None], job_id: int)`
(`EmailMessage` from the standard library's `email.message`); every handler
has the signature `(ctx: HandlerContext, payload: dict) -> None`: `handle_zabbix_event`, `handle_generic_event`.
Rules: problem with an open incident for its `source_key` does nothing; problem whose trigger resolved within
`storm_window_s` reopens (`flap_count + 1`, no notification); otherwise open a new incident and, if
`severity >= min_severity`, queue `notify_email` `{"incident_id": id, "kind": "problem"}` on lane `alerts`.
Recovery resolves the incident `zabbix:<problem_event_id>` and queues a `resolved` notification only if a
`problem` notification was sent for it.

- [ ] **Step 1: failing tests:** `test_problem_opens_incident_and_queues_notification`,
  `test_low_severity_stored_without_notification`, `test_repeat_problem_is_noop`,
  `test_recovery_resolves_and_notifies`, `test_flap_within_window_reopens_silently`,
  `test_flap_after_window_opens_new_incident`,
  `test_recovery_for_unknown_problem_is_done_without_email` (Review Focus 1: no notification job, handler
  returns normally), `test_recovery_after_unsent_problem_sends_nothing`.
- [ ] **Steps 2-4:** fail, implement, pass. **Step 5:** commit `feat: incidents and event handlers`.

### Task 2.5: Emails, SMTP client and notification handler

No new dependency: `email` and `smtplib` are in the standard library.

**Files:** Create `notify/__init__.py`, `notify/messages.py`, `notify/smtp_mail.py`,
`handlers/notify_email.py`; tests `tests/unit/test_messages.py`, `tests/integration/test_notify.py`.

**Interfaces (provides):**
- `def render_email(incident: Incident, kind: Literal["problem", "resolved"], settings: Settings) -> EmailMessage`:
  `From` `mail_from`, `To` the `mail_to` addresses; subject `[Sentinel] <SEVERITY> <subject>: <title>` (or
  `[Sentinel] RESOLVED ...`), with CR and LF in values replaced by spaces; a plain-text body only (no HTML
  part) showing severity name, subject, title, item value, time in UTC
  with "UTC" suffix, and an "Open in Zabbix" link when `event_url` is set; `Message-ID`
  `<sentinel-incident-<id>-<kind>@<domain of mail_from>>`; a resolved email sets `In-Reply-To` and
  `References` to the problem email's `Message-ID`.
- `def render_digest(incidents: list[Incident], window_end: datetime, settings: Settings) -> EmailMessage`
- `def send_email(settings: Settings, msg: EmailMessage) -> None`: `smtplib.SMTP(smtp_host, smtp_port,
  timeout=smtp_timeout_s)`, STARTTLS when `smtp_starttls`, login when `smtp_user` is set, `send_message`.
  Raises `MailError("SMTP not configured")` when `smtp_host`, `mail_from` or `mail_to` is missing, and
  `MailError` on any `smtplib.SMTPException` or `OSError` (timeouts included). The worker passes
  `partial(send_email, settings)` as `ctx.mailer`.
- `handle_notify_email(ctx: HandlerContext, payload: dict) -> None`:
  if a `notifications` row with `ctx.job_id` exists, return (Review Focus 3); count `sent` rows in the last
  `storm_window_s`; `send` → `ctx.mailer(msg)`, then insert a `sent` row; `hold` → insert a `held` row and queue
  `notify_digest` `{"window_end": iso}` on lane `alerts` with `dedup_key="digest:<window_end>"` and
  `available_at=window_end`, so one digest job exists per window however many workers run.
- `handle_notify_digest(ctx: HandlerContext, payload: dict) -> None`: if a `digest` row with `ctx.job_id`
  exists, return; send one digest email of all `held` rows, then mark them `sent` and insert a `digest` row
  (`job_id = ctx.job_id`, `incident_id` NULL).

- [ ] **Step 1: failing tests** (a fake mailer records messages; `smtplib.SMTP` is replaced by a fake for the
  `send_email` tests): `test_email_has_required_fields`, `test_email_contains_no_secrets` (render with
  settings whose tokens and SMTP password are known strings; assert none appears in `msg.as_string()`),
  `test_resolved_email_replies_to_problem` (`In-Reply-To` equals the problem's `Message-ID`),
  `test_email_is_plain_text_only` (one `text/plain` part, no `text/html`),
  `test_newline_in_trigger_name_adds_no_header`,
  `test_send_records_notification`, `test_rerun_same_job_does_not_send_twice`,
  `test_eleventh_in_window_is_held_and_one_digest_job_queued` (twelfth held: still one digest job),
  `test_digest_sends_once_and_marks_sent`, `test_digest_rerun_does_not_resend`,
  `test_send_email_uses_starttls_and_login`, `test_send_email_not_configured_raises`,
  `test_smtp_error_raises_for_retry`, `test_smtp_timeout_raises`,
  `test_smtp_down_ends_dead_after_8_attempts` (Review Focus 2: claim and `fail()` 8 times, making the job
  due again between tries, with a mailer that always raises `MailError`; status `dead`; `stats().dead == 1`).
- [ ] **Steps 2-4:** fail, implement, pass. **Step 5:** commit `feat: email notifications with storm guard`.
  (KB, Task 2.8: record at-least-once delivery and the digest job in the design and schema docs.)

### Task 2.6: Worker

**Files:** Create `worker/__init__.py`, `worker/registry.py`, `worker/main.py`; modify `cli.py`
(`worker --lanes alerts[,checks,slow]`); modify `compose.yaml` **(H)**: service `worker-alerts`
(`worker --lanes alerts`, profile `core`); test `tests/integration/test_alert_flow.py`.

**Interfaces (provides):** `Handler = Callable[[HandlerContext, dict], None]`; `HANDLERS: dict[str, Handler]` mapping `zabbix_event`, `generic_event`,
`notify_email`, `notify_digest`; `def run_once(engine, lanes: list[str], settings, client, mailer) -> bool` (claims and runs at most
one job; `complete(conn, id, attempt=job.attempts)` on success, `fail(conn, id, error, attempt=job.attempts, ...)`
on exception with the error text; on `JobNotHeld` (its lock expired and another run took the job) log and
drop the result; commit after either; returns whether a job ran);
`def run(engine, lanes, settings, stop: threading.Event) -> None` (loop: `run_once`, sleep 1 s when idle,
`reap_expired(conn, max_attempts)` every 30 s, `purge` daily; exits cleanly on SIGTERM).

- [ ] **Step 1: failing tests:** `test_problem_event_reaches_inbox_once` (POST fixture through `TestClient`,
  call `run_once` until False, the fake mailer saw exactly one email), `test_unknown_job_type_fails_job`,
  `test_handler_exception_records_last_error`, `test_sigterm_stops_loop` (set `stop`, `run` returns within 2 s).
- [ ] **Steps 2-4:** fail, implement, pass.
- [ ] **Step 5:** `docker compose --profile core up -d --build`; post `tests/fixtures/zabbix_problem.json` with
  `curl` and a token from `.env`, with `SENTINEL_SMTP_HOST` unset. Expected: job ends `pending` with
  backoff and an "SMTP not configured" `last_error`. Commit `feat: worker`.

### Task 2.7: Test Zabbix stack and media type

**Files (H):** `compose.yaml` profile `zabbix-test`: `zabbix-db` (`mariadb:12.3`, own volume),
`zabbix-server` (`zabbix/zabbix-server-mysql:7.0-alpine-latest`), `zabbix-web`
(`zabbix/zabbix-web-nginx-mysql:7.0-alpine-latest`, `127.0.0.1:8081`), `zabbix-agent`
(`zabbix/zabbix-agent2:7.0-alpine-latest`); `zabbix/sentinel_webhook.js`; `zabbix/setup_test_zabbix.py`.
Generated: `zabbix/media_type_sentinel.yaml` (exported by the setup script through `configuration.export`).
Also **(H)** in `compose.yaml`, profile `mail-test`: `mailpit` (`axllent/mailpit`, tag pinned when added;
*unverified*), SMTP on port 1025 inside the compose network, web page and API on `127.0.0.1:8025`. It
catches every email, so nothing leaves the testbed during tests.

- `sentinel_webhook.js`: reads media type parameters (`{EVENT.ID}`, `{EVENT.RECOVERY.ID}`, `{EVENT.VALUE}`,
  `{TRIGGER.ID}`, `{EVENT.NSEVERITY}`, `{HOST.NAME}`, `{TRIGGER.NAME}`, `{ITEM.LASTVALUE}`, the event date and
  time, a `tz_offset` parameter, a URL and a token), builds the Task 2.1 JSON with an ISO 8601 `event_time`
  including the offset, POSTs with `X-Sentinel-Token`, throws on non-2xx so Zabbix retries.
- `setup_test_zabbix.py` (run with `uv run python zabbix/setup_test_zabbix.py`): through the Zabbix API it
  creates the media type, a user with that media, an action for severity High and above (problem and
  recovery), host "sentinel-testbed" for the agent, item `vfs.file.exists[/tmp/sentinel_trigger]` and a High
  trigger on it; self-monitoring HTTP agent items on the receiver's `/healthz` (High trigger when not
  `ok` for 3 minutes) and `/healthz/queue` (`dead > 0`, Warning); then exports the media type YAML. Safe to re-run: a second run changes nothing.

- [ ] **Step 1:** `docker compose --profile zabbix-test up -d`; wait for the web UI on 127.0.0.1:8081.
- [ ] **Step 2:** run the setup script twice. Expected: second run reports no changes.
- [ ] **Step 3:** `docker compose exec zabbix-agent touch /tmp/sentinel_trigger`. Expected within 2 minutes:
  one `zabbix_event` job and one incident. Remove the file. Expected: incident resolved.
- [ ] **Step 4:** capture the real problem and recovery payloads the media type sent (receiver debug log or
  the `jobs.payload` rows) and replace `tests/fixtures/zabbix_*.json` with them; rerun the check commands.
  If a macro differs from Task 2.1's assumption (for example which ID `{EVENT.ID}` holds in a recovery),
  fix the script and schema, not the fixture.
- [ ] **Step 5:** commit `test: Dockerised Zabbix and Sentinel media type`.

### Task 2.8: Phase 2 sign-off and docs

Needs nothing from the user: emails go to the Mailpit test mailbox. Only Step 6 needs the real SMTP relay
details (open question 9).

- [ ] **Step 0:** `docker compose --profile mail-test up -d`; in `.env` set `SENTINEL_SMTP_HOST=mailpit`,
  `SENTINEL_SMTP_PORT=1025`, `SENTINEL_SMTP_STARTTLS=false`, and test `SENTINEL_MAIL_FROM` and
  `SENTINEL_MAIL_TO` addresses; restart `worker-alerts`. Record the baseline `dead` count from
  `/healthz/queue` (earlier steps ran without SMTP and may have left dead jobs).
- [ ] **Step 1:** problem then recovery through the trigger file. Expected in Mailpit
  (`curl -s 127.0.0.1:8025/api/v1/messages`, API path *unverified*): one problem email and one resolved
  email, shown in the same thread.
- [ ] **Step 2:** fire and clear three times within 5 minutes. Expected: no extra emails; `flap_count == 2`.
- [ ] **Step 3:** stop `worker-alerts`, fire a problem, start it. Expected: the email arrives once.
- [ ] **Step 4:** `curl localhost:8080/healthz/queue`. Expected: `dead` equals the Step 0 baseline. Stop `receiver`: within 5
  minutes the test Zabbix raises the self-monitoring problem; start it again.
- [ ] **Step 5:** `docker compose --profile zabbix-test --profile mail-test stop` (the testbed is production).
- [ ] **Step 6: real relay** (only once open question 9 is answered; otherwise add it to the blocked log and
  go on): the user puts the relay settings in `.env`; check the route with
  `nc -vz <relay host> <port>`; fire one problem. Expected: the email reaches a real test mailbox. Record
  the result in the testbed host doc.
- [ ] **Step 7 `[KB]`:** move phase 2 behaviour into the concept and design docs as current state, update
  `CLAUDE.md`, delete finished tasks here, KB check, commit `docs: phase 2 built`.
- [ ] **Step 8:** ask the user to merge; after the go-ahead merge, tag `v0.2.0`.
