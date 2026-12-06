---
event_type: IssueCommentEvent
avatar: "https://avatars.githubusercontent.com/u/741970?"
user: grondo
date: 2026-12-04
repo_name: flux-framework/flux-core
html_url: https://github.com/flux-framework/flux-core/pull/7967
repo_url: https://github.com/flux-framework/flux-core
---

<a href='https://github.com/grondo' target='_blank'>grondo</a> commented on issue <a href='https://github.com/flux-framework/flux-core/pull/7967' target='_blank'>flux-framework/flux-core#7967</a>.

<small>One point a Claude review brought up is that job-info runs on every rank, so it was skeptical that this had much performance benefit, since the number of subscribers only scales to the number of jobs on the local node, not all jobs in the system like e.g. kvs-watch 