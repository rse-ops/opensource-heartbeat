---
event_type: IssuesEvent
avatar: "https://avatars.githubusercontent.com/u/4038129?"
user: mclarsen
date: 2026-11-23
repo_name: mosra/magnum
html_url: https://github.com/mosra/magnum/issues/701
repo_url: https://github.com/mosra/magnum
---

<a href='https://github.com/mclarsen' target='_blank'>mclarsen</a> open issue <a href='https://github.com/mosra/magnum/issues/701' target='_blank'>mosra/magnum#701</a>.

<p>WebGL 2 on Chrome (ANGLE): attaching framebuffer textures through GL_READ_FRAMEBUFFER causes later clears on the draw framebuffer to be   skipped</p><small>This is not a magnum issue, but I just wanted to tell you about it. When Magnum modifies a framebuffer's attachments, it binds that framebuffer to GL_READ_FRAMEBUFFER so the current draw binding is left alone. That's valid GL, but in Chrome (ANGLE) it triggers a bug. Suppose another framebuffer A is bound for draw, and we attach a texture to framebuffer B through the read binding. The next glClearBufferuiv(GL_COLOR, i, 