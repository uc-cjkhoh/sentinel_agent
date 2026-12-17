---
components: [zabbix/, src/sentinel/receiver/]
---
# Chapter 9: Zabbix, the eyes

**You will:** connect a real monitoring system, so that a real problem on a real machine sends an email.
**Before this:** [chapter 8](08-storm-guard.md).

## The problem
Until now *you* played the part of the broken server, by typing `event ...`. Something must really watch: how full
is the disk, how busy is the processor, is the program still answering? Writing that ourselves would take years,
because every operating system and application is different.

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

For practice we run a **test Zabbix** in containers ([D15](../decisions/d15-dockerised-test-zabbix.md)), so nobody's
real monitoring is touched.

## Words you need
| Zabbix word | Meaning |
|---|---|
| Agent | A small program on the watched machine that answers questions about it |
| Host | A watched machine |
| Item | One thing that is measured, such as "free disk space" |
| Trigger | A rule: "a problem when free space is under 5 %" |
| Media type | A way to tell someone; ours is a webhook |
| Action | "When a trigger fires, use this media type" |

## Build it
### Step 1: containers
```bash
cat >> .env <<EOF_ENV
ZABBIX_DB_PASSWORD=$(openssl rand -hex 16)
ZABBIX_DB_ROOT_PASSWORD=$(openssl rand -hex 16)
EOF_ENV
printf '%s\n' 'ZABBIX_DB_PASSWORD=<random>' 'ZABBIX_DB_ROOT_PASSWORD=<random>' >> .env.example
mkdir -p zabbix
```

```yaml
# add to: compose.yaml (under services)
  zabbix-db:
    image: mariadb:12.3
    profiles: [zabbix]
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_bin
      - --log-bin-trust-function-creators=1
    environment:
      MARIADB_DATABASE: zabbix
      MARIADB_USER: zabbix
      MARIADB_PASSWORD: ${ZABBIX_DB_PASSWORD:?}
      MARIADB_ROOT_PASSWORD: ${ZABBIX_DB_ROOT_PASSWORD:?}
    volumes:
      - zabbix-db:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 5s
      timeout: 5s
      retries: 20

  zabbix-server:
    image: zabbix/zabbix-server-mysql:7.0-alpine-latest
    profiles: [zabbix]
    environment: &zabbix-env
      DB_SERVER_HOST: zabbix-db
      MYSQL_DATABASE: zabbix
      MYSQL_USER: zabbix
      MYSQL_PASSWORD: ${ZABBIX_DB_PASSWORD:?}
    depends_on:
      zabbix-db:
        condition: service_healthy

  zabbix-web:
    image: zabbix/zabbix-web-nginx-mysql:7.0-alpine-latest
    profiles: [zabbix]
    environment:
      <<: *zabbix-env
      ZBX_SERVER_HOST: zabbix-server
      PHP_TZ: UTC
    ports:
      - "127.0.0.1:8081:8080"
    depends_on:
      - zabbix-server

  zabbix-agent:
    image: zabbix/zabbix-agent2:7.0-alpine-latest
    profiles: [zabbix]
    environment:
      ZBX_HOSTNAME: demo-server
      ZBX_SERVER_HOST: zabbix-server
```

Add `zabbix-db:` under `volumes:` at the bottom of the file, next to `mariadb:`. Zabbix gets its **own** database,
so test data never mixes with ours.

```bash
docker compose --profile zabbix up -d
```

The first start takes a few minutes, because Zabbix fills its database. Then open <http://localhost:8081> and log
in as `Admin` with password `zabbix`. Change that password under **User settings > Profile**.

### Step 2: the webhook script
Zabbix runs a small piece of JavaScript for each alert. It translates Zabbix's words into the message our receiver
understands.

```javascript
// file: zabbix/sentinel_webhook.js
var params = JSON.parse(value);

function clean(text, limit) {
    // A macro Zabbix could not fill in arrives as the literal text "{EVENT.ID}".
    if (!text || /^\{.*\}$/.test(text)) {
        return '';
    }
    return String(text).replace(/\s+/g, ' ').substring(0, limit);
}

var severity = clean(params.severity, 32).toLowerCase();
if (severity === 'not classified') {
    severity = 'information';
}

var body = {
    source: 'zabbix',
    source_event_id: clean(params.event_id, 200),
    status: params.event_value === '1' ? 'problem' : 'recovery',
    severity: severity,
    subject: clean(params.host, 200),
    title: clean(params.trigger_name, 200),
    detail: clean(params.item_value, 1024)
};

var request = new HttpRequest();
request.addHeader('Content-Type: application/json');
request.addHeader('X-Sentinel-Token: ' + params.token);
var answer = request.post(params.url, JSON.stringify(body));
var status = request.getStatus();

if (status !== 200 && status !== 202) {
    // Throwing tells Zabbix it failed, so it tries again.
    throw 'Sentinel answered ' + status + ': ' + answer;
}
return 'OK';
```

### Step 3: tell Zabbix about it
1. **Alerts > Media types > Create media type.** Name `Sentinel`, type **Webhook**. Remove the example
   parameters and add these:

   | Name | Value |
   |---|---|
   | `url` | `http://receiver:8080/events` |
   | `token` | your `SENTINEL_WEBHOOK_TOKEN` from `.env` |
   | `event_id` | `{EVENT.ID}` |
   | `event_value` | `{EVENT.VALUE}` |
   | `severity` | `{EVENT.SEVERITY}` |
   | `host` | `{HOST.NAME}` |
   | `trigger_name` | `{TRIGGER.NAME}` |
   | `item_value` | `{ITEM.VALUE}` |

   Paste the script into **Script**. On the tab **Message templates**, add **Problem** and **Problem recovery**
   (the default texts are fine). Save.
2. **Users > Users > Admin > Media > Add.** Type `Sentinel`, send to `sentinel`. Save with **Update**.
3. **Alerts > Actions > Trigger actions > Create action.** Name `Send to Sentinel`. On the tab **Operations**, add
   the user Admin under *Operations* **and** under *Recovery operations*, with `Sentinel` as the media type.

### Step 4: something to watch
We want a problem we can switch on and off, so we watch whether a file exists.

1. **Data collection > Hosts > Create host.** Name `demo-server`, any host group. Add an **Agent** interface: DNS
   name `zabbix-agent`, connect to **DNS**, port `10050`.
2. On that host, **Items > Create item.** Name `Trigger file`, key `vfs.file.exists[/tmp/sentinel_trigger]`,
   update interval `10s`.
3. **Triggers > Create trigger.** Name `Trigger file exists`, severity **High**, expression
   `last(/demo-server/vfs.file.exists[/tmp/sentinel_trigger])=1`.

## Check it works
Break something:

```bash
docker compose --profile zabbix exec zabbix-agent touch /tmp/sentinel_trigger
```

Within about 30 seconds <http://localhost:8025> shows `[Sentinel] HIGH demo-server: Trigger file exists`. Repair it:

```bash
docker compose --profile zabbix exec zabbix-agent rm -f /tmp/sentinel_trigger
```

The "RESOLVED" reply follows. Follow the trail of this one problem: Zabbix > receiver > `jobs` > worker >
`incidents` > `jobs` again > email. You built every step of it after the first.

No email? Walk the same trail: **Reports > Action log** in Zabbix, then `docker compose logs receiver`, then
`db "SELECT * FROM jobs ORDER BY id DESC LIMIT 3\G"`.

Stop Zabbix when you are done (`docker compose --profile zabbix stop`) and commit:
`git add -A && git commit -m "feat: connect Zabbix"`.

## Lessons from the real build
- **"No message defined for media type".** Without message templates Zabbix refuses to send, even though our script
  never uses them. Only the real system could reveal that.
- **Recovery ids are confusing.** In a recovery message `{EVENT.ID}` is still the *problem's* id, and the
  recovery's own id is `{EVENT.RECOVERY.ID}`. That is exactly why we can match the two.
- **Zabbix 7.0 cannot send the time as a plain number.** Its text times depend on the server's time zone, which is
  an hour off for half the year. We avoid that by using our own clock; the real project sends a time-zone offset.
- **Clicking does not repeat.** The real project replaces steps 3 and 4 with a script that calls Zabbix's API and
  can be run any number of times.

## Where this is in the real project
| Mini Sentinel | Real code repository |
|---|---|
| `zabbix/sentinel_webhook.js` | Same path, sending to `/webhooks/zabbix` |
| The clicking | `zabbix/setup_test_zabbix.py` and `zabbix/media_type_sentinel.yaml` |
| Zabbix containers | `compose.yaml`, profile `zabbix-test` |
| How an alert becomes an email | [concepts/metrics-monitoring.md](../concepts/metrics-monitoring.md) |

Next: [chapter 10, ClickHouse checks](10-clickhouse-checks.md).
