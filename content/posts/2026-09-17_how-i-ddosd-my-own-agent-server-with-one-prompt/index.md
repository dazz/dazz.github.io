---
title: "How I DDoSed My Own Agent Server with One Prompt"
date: 2026-09-17T08:00:00+02:00
tags: [ai, coding-agents, guardrails, ci, claude-code]
image: hero.png
draft: true
toc: false
---

I gave Claude Opus a short instruction: "take care of all open pull requests".

By the time I intervened, eight agents were bringing eight pull requests through rebase, CI, review, and merge. Six CI containers ran at once. Host load had reached 66.70, swap sat at 3.6 of 4 GiB. The machine was still running. I just could not steer it any more.

My setup: a self-hosted Orca server manages the git worktrees and terminals, scheduled agents named Reactor, Groomer, and Walker pick up work from GitHub, and a TypeScript CLI I call the Factory owns the repository operations. Earlier steps toward it are in ["When Scripts Turn into a System"]({{< ref "/posts/2026-01-19_scripts-turn-into-system" >}}).

The prompt did not ask for eight workers. Opus saw independent tasks and used the capacity I had given it. Each worker then followed the same repository rules:

1. fetch the current `main` branch;
2. rebase its pull request;
3. resolve conflicts;
4. run the isolated CI gate;
5. push the rebased branch;
6. wait for GitHub Actions and merge after approval.

That works for one pull request. Eight copies formed a feedback loop.

You do not need my scheduler to reproduce this. Several agents, isolated workspaces, one shared integration target: a handful of Claude Code sessions in git worktrees has the same ingredients. "DDoS" is the joke in the title. The accurate name is a rebase storm.

## How correct workers made the host unusable

The first worker rebased and started CI. The other seven did the same in their own worktrees. When one pull request merged, `main` moved forward and every remaining rebase targeted an old commit.

The workers noticed. Their instructions told them to integrate against the current head, so they fetched, rebased again, and restarted their gates. The next merge moved `main` again.

{{< mermaid >}}
flowchart TD
A[PR A merges] --> B[main moves forward]
B --> C[remaining PRs rebase again]
C --> D[remaining PRs restart CI]
D --> E[next PR merges]
E --> B
{{< /mermaid >}}

Git worktrees protected the checkouts from one another. They did not protect the shared integration target, and they shared the same CPU, memory, Docker daemon, and PostgreSQL service.

Every individual action was correct. The failure appeared when the orchestrator multiplied those actions without a global owner for integration.

I had built a parallel implementation system and let it behave like a parallel merge queue.

The reactor had its own gap. Selection required GitHub to report `MERGEABLE`, so approved pull requests with conflicts were invisible to it and had been waiting for manual intervention. My broad prompt handed all of them to Opus at once.

## Stopping without destroying the evidence

I did not want recovery to create a second incident. Several worktrees held rebased commits that had not been pushed. Killing every terminal would have made the machine responsive and thrown away the state I needed to understand it.

So I stopped the queue runner before it dispatched another worker, disabled the Groomer, Walker, and Reactor schedules, and sent the active workers a narrow instruction: stop scheduling new operations, preserve the worktree, report the state, wait.

I paused the six CI containers instead of deleting the batch, and recorded their IDs and log tails in a recovery manifest. No rebase was aborted. No worktree was reset.

The load fell from 66.70 to 1.71. That gave me a responsive machine, not a repair.

## The lock has to start before selection

My first instinct was a concurrency instruction in the orchestrator prompt. The incident had already shown the limit of that. Prompt text guides one agent's choice. It cannot arbitrate between a scheduled reactor, a manual command, and another orchestrator session that start independently.

The second candidate was GitHub's merge queue. It serializes merges, tests each candidate against the head it will land on, and needs no code from me. It also solves a narrower problem than the one I had. My contention did not start at the merge button. It started when eight agents each claimed a pull request, opened a worktree, and ran a PostgreSQL-backed PHP gate on my host. A merge queue would have kept `main` consistent while the machine went to swap.

What I needed was one primitive outside the model. Claude Opus reviewed the proposed fix and put it plainly: "`flock` is the right primitive here." All integration entry points run on one host under one Unix user, so a kernel-backed file lock gives them a common boundary without a coordinator service or a lock database.

The important part is when the runner acquires it. The Reactor must take the lock before it selects a pull request. If selection happens first, two reactors can reserve work and only discover the collision after both agents exist.

{{< admonition type=tip title="I learned" >}}
A lock taken after selection only reports a collision. A lock taken before selection prevents one.
{{< /admonition >}}

The slot then covers the whole session: select one pull request, start its agent in the existing worktree, rebase, run the gate, push, wait for checks, re-read approval and review threads, merge or stop with a recorded outcome. A competing launch exits before it plans anything and prints the recorded holder, so I can see who owns the slot instead of guessing from terminal age or CPU usage.

The first version was a shell wrapper around `flock`. It passed the contention test, and review still found two operational bugs in it: it tightened file permissions well beyond the lock file itself, and it left a lock that could not name its own holder. A blocked launch could report that somebody owned the slot but not who, and my workflow forbids stealing a lock by age or killing an idle-looking agent. That left recovery without a safe next action.

The operation now lives in the Factory CLI instead of a shell runner, with tests for contention, failure release, and a surviving child after an owner crash. Choosing the right primitive was the easy part.

## What the lock does not solve

The slot is local to one host and one Unix user. A second machine would need shared coordination, and any command that bypasses the Factory entry point bypasses the lock, so every supported integration path now calls the same command.

It is a lock, not a semaphore. One holder is right for integration because the target is singular: only one pull request can rebase onto the current `main` and merge without invalidating the next one. Implementation work has no such target, so a counting limit belongs there instead. That host-wide CI budget is still open work.

I then ran the approved queue by hand under the new policy, one pull request at a time, and all of it merged without restarting the loop. That validates the sequence, not the automatic path: the lock change itself is still waiting for my approval. The schedules stay disabled until it lands, until I have triggered contention on purpose, and until I have watched one real pull request hold the slot through GitHub Actions and release it after merge.

One prompt exposed a concurrency policy I had left implicit. The repair gives the host one place where it can say: this pull request owns integration; the others wait.