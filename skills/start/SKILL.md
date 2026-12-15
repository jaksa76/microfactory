---
name: start
description: Start the microfactory loop in the current session — reads the interval from .microfactory/config.yaml and runs /loop <loop_interval> /microfactory:work-next, so each iteration picks the most valuable next piece of work (revise, plan or implement). Use when the user wants to start the factory, start working, start planning or implementing, or turn this session into a factory worker.
---

# Start the loop

Turn this session into a factory worker: each iteration picks the most valuable next piece of work — revising an implementation or a plan, planning a story, implementing one — and does it, repeatedly, until the user stops it. One kind of session does everything; to scale out, start more of them.

## 1. Read configuration

Read `.microfactory/config.yaml` in the project root. If it does not exist, tell the user to run `/microfactory:init-factory` and stop — the loop has no backend to work against.

Take `loop_interval` from the config; if the key is missing, use `10m`. The interval only sets how soon the loop looks again when it is idle: a tick that finds the previous iteration still running does nothing, so long iterations are not cut short.

If `current_sprint_only` is `true` (Jira and Azure DevOps), mention that only issues in the current sprint will be worked on, so the loop may find nothing to do between sprints.

## 2. Update the plugin

Run `claude plugin update microfactory@microfactory --json`. If the result's `updateOutcome` is not `up_to_date` and the update succeeded, tell the user "microfactory updated to <newVersion>: run `/reload-plugins`, then `/microfactory:start` again" and **stop — do not start the loop**, since this session still holds the old skills. If the command fails, skip this step silently and continue.

## 3. Start the loop

Invoke the loop skill with that interval and a dispatch instruction as the target, so each iteration runs in a fresh subagent and this session's context does not grow with every story:

```
/loop <loop_interval> If the subagent you launched earlier is still running, do nothing and end this tick. Otherwise launch one subagent in the background whose whole job is to run /microfactory:work-next and end with a single line: what it did (revised an implementation, revised a plan, planned, implemented, or nothing), the issue key and the outcome — or, when there was no work, work-next's line saying why. Print how many of each it did in this session, the duration of the session, and the last no-work line if the last tick found none.
```

The loop runs the first tick immediately and repeats it on the interval. The session keeps only each subagent's one-line report.

If a subagent cannot be launched, run `/microfactory:work-next` directly in this session instead.

## 4. Report

Tell the user the interval, and that the backlog is the place to watch progress: plans wait in `Awaiting Plan Review` and implementations in `In Review` for them, and when the loop has nothing to do its report names what it is waiting for.
