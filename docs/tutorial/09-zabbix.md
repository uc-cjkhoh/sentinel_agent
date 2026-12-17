---
components: [zabbix/sentinel_webhook.js, zabbix/media_type_sentinel.yaml, zabbix/setup_test_zabbix.py, compose.yaml]
---
# Chapter 9: Zabbix, the eyes

**You will:** connect a real monitoring system, so that a real problem on a real machine sends an email.
**Before this:** [chapter 8](08-storm-guard.md).

## The problem
Until now *you* played the part of the broken server, by typing `event ...`. Something must really watch:
how full is the disk, how busy is the processor, is the program still answering? Writing that ourselves would
take years, because every operating system and application is different.

## The options
| Option | Good | Bad for us |
|---|---|---|
| Write our own checks | Full control | Years of work that others have already done |
| Prometheus with Alertmanager | Popular, great for containers | Another good choice; not the one named |
| Nagios | Very mature | Older design, more work by hand |
| A cloud service | Nothing to run | Sends information about your servers to another company |
| **Zabbix** | Agents for nearly everything, rules, history, webhooks built in | A large program with many menus |

## Why this one
- **The project recorded:** the proposal names Zabbix and gives no reason
  ([D1](../decisions/d1-zabbix-monitoring.md)). What follows from it is written down: Sentinel does **not**
  measure servers itself.
- **In general:** know what you are *not* building. Zabbix finds problems; we turn them into clear, calm
  messages. Two small jobs beat one enormous one.

For practice we run a **test Zabbix** in containers ([D15](../decisions/d15-dockerised-test-zabbix.md)), so
nobody's real monitoring is touched. It watches a Zabbix agent container, where we can make a problem appear and
disappear on purpose.

The Sentinel side is already built. Chapter 5 gave the receiver its `/webhooks/zabbix` route with its own token
(`SENTINEL_ZABBIX_TOKEN`) and the `ZabbixEvent` body check, and chapter 6 gave the worker the `zabbix_event`
handler. This chapter only has to make Zabbix send that body.

## Words you need
| Zabbix word | Meaning |
|---|---|
| Agent | A small program on the watched machine that answers questions about it |
| Host | A watched machine |
| Item | One thing that is measured, such as "free disk space" |
| Trigger | A rule: "a problem when free space is under 5 %" |
| Macro | A placeholder such as `{HOST.NAME}` that Zabbix fills in when it sends a message |
| Media type | A way to tell someone; ours is a webhook |
| Action | "When a trigger fires, use this media type to tell this user" |

## Build it
### Step 1: containers
Zabbix needs two passwords for its own database. Add them to `.env` (never to `.env.example`, which is generated
from the settings class and only lists `SENTINEL_*` values):

```bash
cat >> .env <<EOF_ENV
ZABBIX_DB_PASSWORD=$(openssl rand -hex 16)
ZABBIX_DB_ROOT_PASSWORD=$(openssl rand -hex 16)
SENTINEL_TEST_ZABBIX_ADMIN_PASSWORD=$(openssl rand -hex 16)
EOF_ENV
mkdir -p zabbix
```

The third one is the password for Zabbix's `Admin` user. You type it in step 2; the real project's setup script
(step 6) reads it from `.env`.

```yaml
# add to: compose.yaml (under services, after mailpit)
  # --- Test Zabbix (D15). Test only: stop it when not testing (shared host). ---
  zabbix-db:
    image: mariadb:12.3
    profiles: [zabbix-test]
    environment:
      MARIADB_AUTO_UPGRADE: "1"
      MARIADB_ROOT_PASSWORD: ${ZABBIX_DB_ROOT_PASSWORD:?set in .env}
      MARIADB_DATABASE: zabbix
      MARIADB_USER: zabbix
      MARIADB_PASSWORD: ${ZABBIX_DB_PASSWORD:?set in .env}
    command: ["--character-set-server=utf8mb4", "--collation-server=utf8mb4_bin"]
    volumes:
      - sentinel-zabbix-db:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 5s
      timeout: 5s
      retries: 30

  zabbix-server:
    image: zabbix/zabbix-server-mysql:7.0-alpine-latest
    profiles: [zabbix-test]
    environment: &zabbix-db-env
      DB_SERVER_HOST: zabbix-db
      MYSQL_DATABASE: zabbix
      MYSQL_USER: zabbix
      MYSQL_PASSWORD: ${ZABBIX_DB_PASSWORD:?set in .env}
      MYSQL_ROOT_PASSWORD: ${ZABBIX_DB_ROOT_PASSWORD:?set in .env}
      # Macros such as {EVENT.TIME} are rendered in this zone; the media type
      # parameter tz_offset must match it.
      TZ: UTC
    depends_on:
      zabbix-db:
        condition: service_healthy

  zabbix-web:
    image: zabbix/zabbix-web-nginx-mysql:7.0-alpine-latest
    profiles: [zabbix-test]
    environment:
      <<: *zabbix-db-env
      ZBX_SERVER_HOST: zabbix-server
      PHP_TZ: UTC
    ports:
      - "0.0.0.0:8081:8080"
    depends_on:
      - zabbix-server

  zabbix-agent:
    image: zabbix/zabbix-agent2:7.0-alpine-latest
    profiles: [zabbix-test]
    environment:
      ZBX_HOSTNAME: sentinel-testbed
      ZBX_SERVER_HOST: zabbix-server
```

```yaml
# add to: compose.yaml (under volumes: at the bottom, after sentinel-mariadb)
  sentinel-zabbix-db:
```

What is in it:
- Four services in one profile, `zabbix-test`, so they start only when asked for. The real compose file has a
  comment line saying the test Zabbix has its own database; we left it out.
- **Zabbix gets its own database** (`zabbix-db`), so test data never mixes with Sentinel's queue. It is the same
  MariaDB 12.3 image as ours, with the character set Zabbix requires. `MARIADB_AUTO_UPGRADE` lets a newer image
  upgrade the stored data in place instead of refusing to start.
- `&zabbix-db-env` is a YAML **anchor**: it names the server's environment block, and `<<: *zabbix-db-env` in
  `zabbix-web` copies it. Both need the same database login.
- `TZ: UTC` and `PHP_TZ: UTC` put Zabbix on UTC. Why that matters comes in step 2.
- The agent calls itself `sentinel-testbed`. That name must match the host you create in step 5.
- The web page is published on port 8081. The real project publishes it on all interfaces (`0.0.0.0`) at the
  user's request; on your own computer write `"127.0.0.1:8081:8080"`.

Start it, together with the rest:

```bash
docker compose --profile core --profile mail-test --profile zabbix-test up -d
```

The first start takes a few minutes, because Zabbix fills its database. Then open <http://localhost:8081> and log
in as `Admin` with the image's public default password `zabbix`. Change it at once to your
`SENTINEL_TEST_ZABBIX_ADMIN_PASSWORD` under **User settings > Profile**.

### Step 2: the webhook script
For each alert, Zabbix runs a small piece of JavaScript that we give it. Ours turns Zabbix's macros into the
`ZabbixEvent` body that the receiver checks (chapter 5) and posts it.

```javascript
// file: zabbix/sentinel_webhook.js
// Zabbix webhook media type script: sends a problem or recovery to Sentinel Agent.
// Runs in Zabbix's JavaScript engine (Duktape, ES5): no let/const or arrow functions.
//
// Parameters (media type): event_id={EVENT.ID}, recovery_event_id={EVENT.RECOVERY.ID},
// trigger_id={TRIGGER.ID}, severity={EVENT.NSEVERITY}, host={HOST.NAME},
// trigger_name={TRIGGER.NAME}, item_value={ITEM.LASTVALUE}, event_date={EVENT.DATE},
// event_time={EVENT.TIME}, recovery_date={EVENT.RECOVERY.DATE},
// recovery_time={EVENT.RECOVERY.TIME}, tz_offset (the Zabbix server's UTC offset, e.g.
// +00:00), zabbix_url (frontend base URL), url (Sentinel receiver), token.
//
// In a recovery message {EVENT.ID} is the problem event and {EVENT.RECOVERY.ID} the
// recovery event; in a problem message {EVENT.RECOVERY.ID} stays unresolved. So the
// recovery id decides which one this is. A non-2xx answer throws, and Zabbix retries.

var UNRESOLVED = /^\{[A-Z0-9_.$]+\}$/;

function given(value) {
    return typeof value === 'string' && value !== '' && value !== '*UNKNOWN*' &&
        !UNRESOLVED.test(value);
}

// The receiver rejects longer values (422), and a rejected event would be lost.
function cut(text, max) {
    text = String(text);
    return text.length > max ? text.substring(0, max - 3) + '...' : text;
}

function isoTime(date, time, offset) {
    // Zabbix gives "2026.12.15" and "10:00:00".
    return date.replace(/\./g, '-') + 'T' + time + offset;
}

var params = JSON.parse(value);
var isRecovery = given(params.recovery_event_id);
var problemId = params.event_id;
var body = {
    event_id: isRecovery ? params.recovery_event_id : problemId,
    problem_event_id: isRecovery ? problemId : null,
    event_value: isRecovery ? 0 : 1,
    trigger_id: params.trigger_id,
    severity: params.severity,
    host: cut(params.host, 255),
    trigger_name: cut(params.trigger_name, 512),
    item_value: given(params.item_value) ? cut(params.item_value, 1024) : '',
    event_time: isRecovery
        ? isoTime(params.recovery_date, params.recovery_time, params.tz_offset)
        : isoTime(params.event_date, params.event_time, params.tz_offset),
    event_url: given(params.zabbix_url)
        ? params.zabbix_url.replace(/\/+$/, '') + '/tr_events.php?triggerid=' +
          encodeURIComponent(params.trigger_id) + '&eventid=' + encodeURIComponent(problemId)
        : null
};

var request = new HttpRequest();
request.addHeader('Content-Type: application/json');
request.addHeader('X-Sentinel-Token: ' + params.token);
var response = request.post(params.url, JSON.stringify(body));
var status = request.getStatus();
Zabbix.log(4, '[Sentinel webhook] HTTP ' + status + ' for event ' + body.event_id);
if (status < 200 || status >= 300) {
    throw 'Sentinel receiver answered HTTP ' + status + ': ' + String(response).substring(0, 200);
}
return 'OK';
```

Read it from the bottom up:
- **Sending.** `HttpRequest` is Zabbix's built-in way to call a web address. The token goes in the
  `X-Sentinel-Token` header, just like the `event` helper from chapter 5. Any answer outside 200-299 **throws**, and a throw tells
  Zabbix the message failed, so Zabbix tries again. The receiver answers 202 for a new event and 200 for a repeat
  (chapter 5); both count as success.
- **Problem or recovery?** Zabbix uses one script for both. In a problem message the macro
  `{EVENT.RECOVERY.ID}` has no value yet, and Zabbix leaves the macro text itself, `{EVENT.RECOVERY.ID}`, in the
  parameter. `given()` spots that with the `UNRESOLVED` pattern. So: a real recovery id means "recovery".
- **Which id is which.** In a recovery message `{EVENT.ID}` is still the *problem's* id. The body sends it as
  `problem_event_id`, which is how the worker finds the incident to resolve.
- **Severity as a number.** `{EVENT.NSEVERITY}` gives 0-5 instead of a word, and `Severity.parse` (chapter 5)
  accepts digits. A number does not change when someone renames a severity in Zabbix.
- **Times with a zone.** Zabbix gives the date and time as plain text, in the Zabbix server's time zone and
  without saying which zone that is. The receiver refuses a time without a zone (chapter 5), so `isoTime` glues
  on `tz_offset`, a parameter you set to match the server: `+00:00`, because compose runs Zabbix on UTC.
- **Lengths.** `cut()` shortens text to the limits of the `ZabbixEvent` check (255, 512, 1024 characters). A
  value that is too long would get a 422 answer, Zabbix would retry the same body a few times and then give up,
  and the event would be lost.
- **A link back.** `event_url` points to the event's page in the Zabbix web frontend; the email shows it as
  "Open in Zabbix" (chapter 7).
- **Old JavaScript.** Zabbix runs scripts in Duktape, an engine that only knows ES5, the JavaScript of 2009. So
  `var` and `function`, never `let`, `const` or `=>`.

### Step 3: the media type
A **media type** tells Zabbix how to deliver a message: here, "run this script with these parameters". In the
frontend: **Alerts > Media types > Create media type**. Name `Sentinel Agent`, type **Webhook**. Remove the
example parameters and add these fifteen (the order does not matter):

| Name | Value |
|---|---|
| `event_id` | `{EVENT.ID}` |
| `recovery_event_id` | `{EVENT.RECOVERY.ID}` |
| `trigger_id` | `{TRIGGER.ID}` |
| `severity` | `{EVENT.NSEVERITY}` |
| `host` | `{HOST.NAME}` |
| `trigger_name` | `{TRIGGER.NAME}` |
| `item_value` | `{ITEM.LASTVALUE}` |
| `event_date` | `{EVENT.DATE}` |
| `event_time` | `{EVENT.TIME}` |
| `recovery_date` | `{EVENT.RECOVERY.DATE}` |
| `recovery_time` | `{EVENT.RECOVERY.TIME}` |
| `tz_offset` | `+00:00` |
| `zabbix_url` | `http://127.0.0.1:8081` |
| `url` | `http://receiver:8080/webhooks/zabbix` |
| `token` | your `SENTINEL_ZABBIX_TOKEN` from `.env` |

Paste the script into **Script**. Set the timeout to `10s`. On the **Options** tab set attempts to `3` and the
attempt interval to `10s`. On the **Message templates** tab add two templates; our script never reads them, but
Zabbix will not send without them:

| Message type | Subject | Message |
|---|---|---|
| Problem | `Problem: {EVENT.NAME}` | `{EVENT.NAME} on {HOST.NAME}` |
| Problem recovery | `Resolved: {EVENT.NAME}` | `{EVENT.NAME} on {HOST.NAME} resolved` |

Save. Two values deserve a word:
- `url` uses the name `receiver`, not `localhost`. The script runs inside the `zabbix-server` container, and
  inside compose each service reaches the others by name.
- `token` is a secret, now stored in Zabbix's database. Treat a Zabbix export like `.env`.

The real project keeps this media type as a file, `zabbix/media_type_sentinel.yaml`, written by Zabbix's own
export. Its parameters look like this (excerpt):

```yaml
      parameters:
        - name: severity
          value: '{EVENT.NSEVERITY}'
        - name: token
          value: <SENTINEL_ZABBIX_TOKEN>
        - name: trigger_id
          value: '{TRIGGER.ID}'
```

Note the token's value: `<SENTINEL_ZABBIX_TOKEN>` is a **placeholder**, not the token. The export contains the
real token, so the setup script (step 6) replaces it with this text before writing the file, and checks that the
real token is no longer in it. That way the file can live in git and the secret stays in `.env`. Anyone who
imports this file into a Zabbix by hand must first put the real token in its place, or the receiver answers 401
to every alert. The rest of the file is the script from step 2 again, the timeout and the two message templates.

### Step 4: who gets told, and when
1. **Users > Users > Create user.** Username `sentinel-notify`, any long random password (nobody logs in with
   it), group **No access to the frontend**. On the **Media** tab add type `Sentinel Agent`, send to
   `sentinel` (our script ignores this field, but Zabbix requires it). On the **Permissions** tab choose the role
   **Super admin role**. Save.
2. **Alerts > Actions > Trigger actions > Create action.** Name `Sentinel Agent: High and above`. Add the
   condition **Trigger severity** *is greater than or equals* **High**. On the **Operations** tab, under
   *Operations* add "send message" to the user `sentinel-notify` via `Sentinel Agent`, and do the same under
   *Recovery operations*. Save.

The user exists only to receive messages, which is why it cannot open the web frontend. In general, Zabbix sends
a user alerts only about hosts that user may read, and the Super admin role may read every host.

The action already filters on High and above, and Sentinel filters again with `min_severity` (chapter 7). That is
on purpose: Zabbix decides what reaches Sentinel, Sentinel decides what reaches people.

### Step 5: something to watch
We want a problem we can switch on and off, so we watch whether a file exists.

1. **Data collection > Host groups > Create host group.** Name `Sentinel test`.
2. **Data collection > Hosts > Create host.** Host name `sentinel-testbed`, group `Sentinel test`. Add an
   **Agent** interface: DNS name `zabbix-agent`, connect to **DNS**, port `10050`.
3. On that host, **Items > Create item.** Name `Sentinel trigger file exists`, type **Zabbix agent**, key
   `vfs.file.exists[/tmp/sentinel_trigger]`, type of information **Numeric (unsigned)**, update interval `30s`.
4. **Triggers > Create trigger.** Name `Trigger file /tmp/sentinel_trigger exists`, severity **High**,
   expression `last(/sentinel-testbed/vfs.file.exists[/tmp/sentinel_trigger])=1`.

`vfs.file.exists` answers 1 when the file is there and 0 when not. The trigger fires when the last answer is 1
and clears by itself when it becomes 0 again.

### Step 5b (optional): Zabbix watches Sentinel
Chapter 5 asked who watches the watchman. Zabbix can: it reads the receiver's `/healthz` page like any other
measurement. On the host `sentinel-testbed`:

1. **Items > Create item.** Name `Sentinel receiver health`, type **HTTP agent**, key `sentinel.healthz`, URL
   `http://receiver:8080/healthz`, required status codes `200,503`, timeout `5s`, type of information
   **Character**, update interval `30s`. On the **Preprocessing** tab add **JSONPath** with the parameter
   `$.status`, so the item stores only the word from the answer (`ok` when all is well).
2. **Triggers > Create trigger.** Name `Sentinel receiver not healthy for 3 minutes`, severity **High**, expression
   `nodata(/sentinel-testbed/sentinel.healthz,3m)=1 or last(/sentinel-testbed/sentinel.healthz)<>"ok"`.

`nodata(...,3m)=1` fires when no answer at all came for 3 minutes: the receiver is down. The second half fires
when it answers, but not with `ok`. The status codes include 503 so that an "unhealthy" answer is still stored and
read, instead of counting as a failed check. The real setup script also adds an item for the `dead` count from
`/healthz/queue`, with a Warning trigger when it is above 0.

### Step 6: the real project does steps 3-5 with a script
Clicking cannot be repeated exactly, and nobody can review a click. The real project replaces steps 3 to 5 with
`zabbix/setup_test_zabbix.py`, about 700 lines that talk to the **Zabbix API** (the same actions as the frontend,
sent as JSON requests to `http://127.0.0.1:8081/api_jsonrpc.php`). We do not copy it here. What it does, in
order:

1. Reads `SENTINEL_ZABBIX_TOKEN` and `SENTINEL_TEST_ZABBIX_ADMIN_PASSWORD` from `.env`, and logs in as `Admin`.
   On a fresh Zabbix it logs in with the public default `zabbix` and changes the password to the one from `.env`.
2. Creates or updates the `Sentinel Agent` media type from `zabbix/sentinel_webhook.js` and the fifteen
   parameters above, with 3 attempts 10 seconds apart and the two message templates.
3. Creates the `sentinel-notify` user, the `Sentinel test` group, the `sentinel-testbed` host, the trigger-file
   item and trigger from step 5.
4. Adds the self-monitoring from step 5b, plus the item and trigger for the `dead` count from `/healthz/queue`.
5. Creates the action `Sentinel Agent: High and above` from step 4.
6. Creates a second, **read-only** API user and token, allowed to call only `trigger.get`, `history.get` and
   `hostgroup.get`, and writes `SENTINEL_ZABBIX_API_URL` and `SENTINEL_ZABBIX_API_TOKEN` into `.env`. Chapter 11
   uses them to read the values around an incident.
7. Exports the media type to `zabbix/media_type_sentinel.yaml`, with the token replaced by the placeholder from
   step 3.
8. Prints what it changed, or `no changes`.

Every step first looks at what is there and changes only what differs. That makes the script **idempotent**: run
it twice and the second run prints `no changes`. In the real repository, after the containers are up:

```bash
uv run python zabbix/setup_test_zabbix.py
```

Its README says to run it again after every change to `zabbix/sentinel_webhook.js`, so the media type in Zabbix
always matches the file in git.

## Check it works
Break something:

```bash
docker compose exec zabbix-agent touch /tmp/sentinel_trigger
```

The item is read every 30 seconds, so within about a minute <http://localhost:8025> shows
`[Sentinel] HIGH sentinel-testbed: Trigger file /tmp/sentinel_trigger exists`, with `Value: 1` and an "Open in
Zabbix" link in the body. Repair it:

```bash
docker compose exec zabbix-agent rm -f /tmp/sentinel_trigger
```

The `[Sentinel] RESOLVED ...` reply follows. Follow the trail of this one problem: Zabbix > webhook script >
receiver > `jobs` > worker > `incidents` > `jobs` again > email. You built every step of it after the first.

If you built step 5b, stop the receiver for a few minutes: `docker compose stop receiver`. Within about 3
minutes Zabbix's **Monitoring > Problems** page shows `Sentinel receiver not healthy for 3 minutes`. Do not wait
for an email: Zabbix's alert would travel through the very receiver that is down, so after 3 attempts it gives
up. Start it again with `docker compose --profile core start receiver`. (The real project's sign-off saw this
problem open 160 seconds after the receiver stopped.)

No email from the trigger file? Walk the same trail:
1. In Zabbix, **Reports > Action log**: did the action run, and what did the script answer? A 401 means a wrong
   token, a 422 a body the receiver refused.
2. `docker compose logs receiver`: did the request arrive?
3. `db "SELECT id, job_type, status, last_error FROM jobs ORDER BY id DESC LIMIT 3"`: did the worker run it?

(*Unverified*: the clicking steps were not run for this tutorial; the menu names are those of Zabbix 7.0 and may
differ slightly. The real project ran the same check through its setup script on the testbed, many times, up to
the final end-to-end run on `v0.4.0`.)

Stop Zabbix when you are done, because it uses about 300 MiB of memory: `docker compose --profile zabbix-test
stop`. Commit: `git add -A && git commit -m "feat: connect Zabbix"`.

## Lessons from the real build
- **"No message defined for media type".** Zabbix refuses to send without message templates, even though our
  script never uses them. Only the real system showed it (phase 2 ledger, step 2.7, and
  [design.md](../architecture/design.md)); the setup script keeps a comment: "Zabbix still needs a template per
  event kind."
- **Recovery ids are confusing.** In a recovery message `{EVENT.ID}` is still the problem's id, and the recovery's
  own id is `{EVENT.RECOVERY.ID}`. The project confirmed this on the real system before relying on it (commit
  `2c80ec6`), and the test fixtures in `tests/fixtures/` are payloads the media type
  really sent.
- **A time without a zone is a guess.** Zabbix writes `{EVENT.DATE}` and `{EVENT.TIME}` as text in the
  server's own time zone, without saying which zone that is, and the phase 2 review checked that Zabbix 7.0 has
  no macro for the time as a plain Unix number. The project runs Zabbix on UTC (`TZ: UTC` in
  compose, with a comment that `tz_offset` must match it), the script sends the offset with every time, and the
  receiver refuses any time without a zone. So a time is never silently hours off.
- **A rejected event is a lost event.** A long text item value got a 422 from the receiver, Zabbix gave up after
  its retries, and the alert was gone. The fix (commit `b92581f`) is `cut()` in the script, which shortens each
  value to the receiver's limit.
- **Check the assumption, not just the code.** The test Zabbix first ran its database on MariaDB 11.4, on the
  belief that Zabbix 7.0 refused newer versions. That was never checked; Zabbix 7.0.32 supports 12.3, as
  [D15](../decisions/d15-dockerised-test-zabbix.md) said all along. Commit `844ea55` moved it back and added
  `MARIADB_AUTO_UPGRADE`, so the stored data was upgraded in place and Zabbix never reused event ids Sentinel had
  already seen.
- **Clicking does not repeat.** Hence the setup script, which can be run any number of times.

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `zabbix/sentinel_webhook.js` | Same path, same file |
| Steps 3-5 (clicking) | `zabbix/setup_test_zabbix.py`, which also adds self-monitoring and the read-only API user |
| The media type | `zabbix/media_type_sentinel.yaml`, exported by the setup script, token as a placeholder |
| Zabbix containers | `compose.yaml`, profile `zabbix-test`, volume `sentinel-zabbix-db` |
| The receiver route and the handler | `src/sentinel/receiver/routes_events.py` and `src/sentinel/handlers/zabbix_event.py` (chapters 5 and 6) |
| How an alert becomes an email | [concepts/metrics-monitoring.md](../concepts/metrics-monitoring.md) |

Next: [chapter 10, ClickHouse checks](10-clickhouse-checks.md).
