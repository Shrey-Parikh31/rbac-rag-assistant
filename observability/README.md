# Observability

Four experiments in `reliability/` broke this service on purpose. Three of the
four failures they found were invisible to every metric the service collected
about itself, and that is the problem this directory exists to solve.

| The failure | What the server reported |
|---|---|
| 1 in 5 connections refused before the process saw them | 100% availability |
| one pod at its CPU limit, its replacement serving nothing | 100% availability, no errors |
| the wrong document returned for half of all questions | 200 OK, fast |
| a revoked token still working on one pod | 200 OK, to the wrong person |

None of those are subtle once you know to look. All four return success. **A
system can fail completely in ways that never produce an error**, and an error
ratio is the metric most monitoring starts and ends with.

## Two sources, because one of them cannot see enough

```
                    the deployment                       somewhere else
   ┌──────────────────────────────────────┐        ┌──────────────────────┐
   │  serve.py ── /metrics                │        │  GitHub Actions      │
   │    counters, histogram, gauges       │        │    every 15 minutes  │
   └───────────────┬──────────────────────┘        │    probe.py          │
                   │ scraped by Prometheus         └───────────┬──────────┘
                   │ (the CI cluster)                          │ Influx line
                   ▼                                           ▼ protocol
            service.json                                    slo.json
        "inside the process"                        "the promise, from outside"
```

**`service.json` is fed by Prometheus scraping `/metrics`.** It is exact about
everything that reached the process and silent about everything that did not.

**`slo.json` is fed by `probe.py`,** which runs on a machine that is not part of
the deployment and asks over the public internet. It measures DNS, TLS, the
platform, the cold start and the answer, because a user does.

### Why the objective is measured from outside

The service runs on Cloud Run with `--max-instances 1` and scales to zero. A
Prometheus scraping it would find, after any quiet period, a process that has
just started with its counters at zero. `rate()` over that is not a traffic
figure, it is a restart detector. Scraping would only work with an instance
pinned up permanently, which costs real money every month for a portfolio
project that is idle most of the day.

So the numbers that back the SLO come from the probe, and that turns out to be
the better answer rather than a consolation. The probe counts the requests the
server could not: the connection it refused, the certificate that expired, the
seven seconds a user waited for a container to boot.

### What the probe still cannot see

Being clear about the next blind spot is the job, not a disclaimer.

- **Real users.** Five requests every fifteen minutes from one datacentre is a
  sample, not traffic. A failure that only affects one browser, one country or
  one question is invisible here.
- **Anything between the probes, and the gaps are much bigger than the cron
  says.** The schedule asks for every 15 minutes. Measured over the first three
  days of real scheduling: **23 runs, one roughly every three hours, longest gap
  4h57m.** GitHub's scheduled workflows on free runners are best effort, and a
  high-frequency cron is a request rather than a promise.

  This shipped as a bug. The alert windows were sized from the cron, so a
  ten-minute window was empty almost always, the expression returned no data
  instead of a result, and `KbUnreachableFromOutside` **could not fire at all**.
  It looked exactly like an alert that had never needed to. The windows were
  widened to six hours, two missed probes at the rate observed in October, and
  `KbProbeStopped` was added as the dead man's switch, because every other
  probe alert goes quiet when the probe itself stops.

  **Then it happened again, without anyone touching the code.** Re-measured on
  2026-12-13 across the 60 most recent runs, the delivery gap had drifted:
  median **8.5h**, maximum **25.8h**, minimum 4.0h, and **47 of 59 gaps over
  six hours**. So the six-hour windows were broken too, in both directions at
  once. `KbUnreachableFromOutside` was back to evaluating an empty window four
  times in five, and `KbProbeStopped` would have fired during 80% of ordinary
  quiet periods, which is the kind of alert somebody silences in a week and
  takes the dead man's switch down with it.

  The windows are 30 hours now, above the largest gap ever observed here, and
  both rules were relabelled `ticket` rather than `page`. **The honest reading
  is that the number was never the bug.** Both versions were derived from the
  behaviour of a scheduler this project does not own, cannot measure ahead of
  time, and which changes without notice. Sizing a window against GitHub's
  free-tier scheduling is guessing at someone else's capacity planning. A probe
  that must support a page needs a scheduler with a delivery guarantee, such as
  Grafana Cloud Synthetic Monitoring or any cron on a machine that is always
  on. That is a real piece of work and it is listed as not done, rather than
  papered over with a third guess at the window.

  A side effect worth knowing: at a three-hour cadence the container is almost
  always asleep when probed, so nearly every run begins with a cold start. That
  makes the cold-start panel sharper and the latency figure a poor stand-in for
  what a typical user experiences.

- **Only the first check of a run can see a cold start.** Everything after it
  is talking to a container that is already awake. This caught the project out:
  `unauthenticated` used to run first, absorbed the wake-up, and `health` was
  only ever measured warm, maximum 63.5ms. The cold-start panel reads
  `check="health"` and so displayed **No data**, which on a dashboard is
  indistinguishable from "nothing happened". The 2.23 second wake-up that
  proved it was sitting under the `unauthenticated` label the whole time, where
  nobody had a reason to look. `health` is first now, and `test_probe.py`
  asserts it.
- **Why.** The probe says a request took 7.6 seconds. Whether that was a cold
  start, a slow embedding call or the network is a question for `service.json`,
  and answering it is what tracing would be for.

## The five checks

Each exists for a specific failure, and `test_probe.py` serves that failure to
the probe and requires it to notice.

| Check | Fails when |
|---|---|
| `unauthenticated` | the service stops asking strangers for a token |
| `health` | it is unreachable; its duration is the closest thing to a cold-start measurement, which is why it is **first in the list** and must stay there |
| `search_hit` | a known question stops returning its known document, which is an index that loaded wrong and is answering confidently from the wrong file |
| `search_refused` | a student is not refused, **or is refused in words that describe what was refused** |
| `corpus` | the catalogue names a document the caller may not read |

**Three of the five are about access control, not uptime.** They can all fail
while availability is 100%, which is why they have their own panel and why
`KbAccessControlFailing` is the one rule in this repository written to fire on
a single failed sample. Written to: like every rule here it is unit tested and
deployed nowhere, so today the panel is the only thing that would show it. See
the note at the top of [`../reliability/README.md`](../reliability/README.md).

### It costs nothing to run

Every question the probe asks is already in `vectors.json`, so no check reaches
the embedding provider and no run spends the API budget. That is a property,
not a coincidence: changing a question here would start billing the project once
every fifteen minutes, quietly, forever.

## Setting it up

The probe prints its measurements with no credentials at all, so this works
before anyone has a Grafana account:

```bash
python observability/probe.py --url https://kb-zv5i45k6sq-uc.a.run.app
```

To send them somewhere that keeps them, three secrets are needed in the GitHub
repository, under Settings, Secrets and variables, Actions:

| Secret | Where it comes from |
|---|---|
| `GRAFANA_PUSH_URL` | Grafana Cloud, your stack, Prometheus, "Send Metrics". Take the remote-write URL and replace the path with `/api/v1/push/influx/write` |
| `GRAFANA_USER` | the numeric instance ID shown on the same page |
| `GRAFANA_TOKEN` | a Cloud Access Policy token with the `metrics:write` scope |

Until all three exist the scheduled job still runs and still prints, and says
`no Grafana credentials set; printed only` rather than failing. A monitoring job
that goes red for a missing credential teaches whoever owns it to ignore a red
monitoring job.

Then import both dashboards: Dashboards, New, Import, upload the file from
`dashboards/`, and pick the Prometheus data source when asked.

## Why Influx line protocol

Prometheus's own `remote_write` is protobuf inside snappy inside HTTP, which
means a client library, which means a dependency, in the one component whose job
is to keep working when other things do not. Grafana Cloud also accepts InfluxDB
line protocol at `/api/v1/push/influx/write` and turns `measurement,tag=v field=1`
into `measurement_field{tag="v"}`. That is one `urllib` call and no dependencies,
and the metric names come out the same.

## Files

| | |
|---|---|
| `probe.py` | the five checks, and the push |
| `test_probe.py` | eleven tests that make the probe fail on purpose |
| `check_dashboards.py` | extracts every panel query so CI can parse it and verify it names a metric something actually emits |
| `dashboards/slo.json` | the objective, from outside |
| `dashboards/service.json` | counters, latency, breaker state, token versions, per-pod load |

The dashboards are plain JSON and are meant to be edited in Grafana and exported
back. CI does not check that they look good; it checks that every query parses
and that no panel asks for a metric that does not exist, which are the two ways
a dashboard silently becomes decoration.
