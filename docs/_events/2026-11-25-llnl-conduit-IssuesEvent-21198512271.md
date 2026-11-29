---
event_type: IssuesEvent
avatar: "https://avatars.githubusercontent.com/u/2072964?"
user: BradWhitlock
date: 2026-11-25
repo_name: llnl/conduit
html_url: https://github.com/llnl/conduit/issues/1742
repo_url: https://github.com/llnl/conduit
---

<a href='https://github.com/BradWhitlock' target='_blank'>BradWhitlock</a> open issue <a href='https://github.com/llnl/conduit/issues/1742' target='_blank'>llnl/conduit#1742</a>.

<p>Add overload of compact_to() that will force alignment of data</p><small>I tried copying to GPU by using `Node::compact_to()` with the appropriate allocator. It was nice and simple. Then in some of my Axom tests I ran into mysterious problems down in HIP and CUDA. CUDA threw an exception suggesting alignment problems. When I printed my mesh `dtype` info for all the nodes, my matset arrays all had odd offsets relative to the base pointer. This was due to the various little strings in the mesh metadata that threw off the alignment....</small><a href='https://github.com/llnl/conduit/issues/1742' target='_blank'>View Comment</a>