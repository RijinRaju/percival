---
title: How to change a Celery beat schedule without restarting
description: Celery beat reads beat_schedule once at startup. Four ways to change a periodic task's schedule at runtime without restarting beat or workers, with code.
---

# How to change a Celery beat schedule without restarting

You want a periodic task to run every 5 minutes instead of every hour. You
edit `beat_schedule`, and nothing happens until you redeploy and restart beat.
This page explains why, and walks through the four ways to change a Celery
beat schedule at runtime, from plain code to a UI.

## Why beat ignores your change

By default Celery beat uses `celery.beat.PersistentScheduler`. It reads
`app.conf.beat_schedule` once, when beat starts, and keeps its own copy in a
local `celerybeat-schedule` file. Editing the config later changes nothing in
the running process.

```python
# proj/celery.py
app.conf.beat_schedule = {
    "send-digest": {
        "task": "proj.tasks.send_digest",
        "schedule": crontab(hour=9, minute=0),
    },
}
```

So with the default scheduler, changing a schedule means: edit code, deploy,
restart beat. If your workers also need new code for the change, they need a
restart too, and until every worker is on the new deploy, some of them run the
old version of the task on the new schedule. That last part is how duplicate
or wrong runs happen during a rollout.

To change schedules without restarts you need a scheduler that keeps its
schedules in a shared store and re-reads them while it runs.

## Option 1: django-celery-beat (Django projects)

[django-celery-beat](https://github.com/celery/django-celery-beat) stores
schedules in your Django database and edits them in the Django admin.

```
celery -A proj beat -S django_celery_beat.schedulers:DatabaseScheduler
```

Change a `PeriodicTask` in the admin or in code and beat notices the change
without a restart:

```python
from django_celery_beat.models import PeriodicTask, IntervalSchedule

every_5m, _ = IntervalSchedule.objects.get_or_create(
    every=5, period=IntervalSchedule.MINUTES
)
task = PeriodicTask.objects.get(name="send-digest")
task.interval = every_5m
task.crontab = None
task.save()
```

**Good fit if** you're already on Django and happy with the admin.
**Not a fit if** your Celery app runs with FastAPI, Flask or plain Python,
since it needs Django models and migrations.

## Option 2: RedBeat (any Celery app, code only)

[RedBeat](https://github.com/sibson/redbeat) keeps schedules in Redis. Any
process that can reach Redis can create or change an entry, and beat picks it
up on its next check.

```
pip install celery-redbeat
celery -A proj beat -S redbeat.RedBeatScheduler
```

```python
from celery.schedules import crontab
from redbeat import RedBeatSchedulerEntry
from proj.celery import app

entry = RedBeatSchedulerEntry(
    "send-digest",
    "proj.tasks.send_digest",
    crontab(minute="*/5"),
    app=app,
)
entry.save()  # creates or overwrites the schedule in Redis
```

RedBeat also takes a lock in Redis, so a second beat instance waits instead of
firing every task twice.

**Good fit if** you're fine changing schedules from a script or a shell.
**The catch:** there's no UI, and by default beat can take up to 5 minutes to
see a new entry.

## Option 3: write your own scheduler

You can subclass `celery.beat.Scheduler`, load entries from your own database
in `setup_schedule()`, and refresh them in `tick()`. It works, but you now own
locking (so two beats never both fire), change detection, timezone handling
and daylight saving time. Most teams that go this way end up rebuilding
RedBeat.

## Option 4: a UI on top of RedBeat (Percival)

[Percival](../index.md) is an open-source control panel built on RedBeat. You
edit a crontab or interval in the browser and beat picks it up within 15
seconds. No redeploy, no restarts, and it works with any Celery 5.3+ app on
Redis.

```
pip install percival
celery -A proj beat -S percival.beat.Scheduler
```

On top of what RedBeat does, it adds:

- **Per-schedule timezones.** "9:00 in Asia/Kolkata" stays 9:00 local,
  daylight saving time included.
- **A stale worker gate.** A schedule can require a code version, so a worker
  still on the old deploy hands the task back instead of running old code on
  the new schedule.
- **Duplicate protection** with `@once_per`.
- **A heartbeat and audit log**, so you can see that beat picked up your
  change and who made it.

Already have a `beat_schedule`? `percival import` copies it into Redis in one
step. See [Moving an existing beat_schedule](../guide/import.md).

## Which one should you use?

| | change without restart | UI | works without Django | pickup time |
|---|---|---|---|---|
| Default `PersistentScheduler` | no | no | yes | restart |
| django-celery-beat | yes | Django admin | no | seconds |
| RedBeat | yes | no | yes | up to 5 min by default |
| Percival | yes | yes | yes | about 15 s |

- On Django and only need edits in the admin: **django-celery-beat**.
- Need runtime changes from code, no UI: **RedBeat**.
- Need a UI outside Django, or protection from stale workers and duplicate
  runs during deploys: **[try Percival](../index.md#quickstart)**, or run the
  [demo](../index.md#see-it-without-touching-your-code) in one command.
