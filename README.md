# Product Engineering for Pi

A Pi package of 38 skills adapted from `phuryn/product-engineering` at
`dac1580f8adaa3c4f63f2a2bd4d6b032d892bb24`. See `LICENSE.md` for the upstream
MIT license. This is a skill-only package: it does not install Claude Code
plugins, register executable Pi extensions, or change the built-in tools.

From the checkout, install globally with `pi install .` or just for the current
project with `pi install /path/to/product-engineering-pi -l` (run from that
project). A one-session option is `pi --skill /path/to/product-engineering-pi/skills`.
Once pushed to a Git host, install using `pi install git:github.com/OWNER/product-engineering-pi`.

Inside Pi, try:

| Command | Workflow |
| --- | --- |
| `/skill:start-here` | Choose the next step for a product change |
| `/skill:code-review` | Review a branch or diff |
| `/skill:ship-check` | Prepare a release-readiness packet |
| `/skill:retro` | Turn a repeated problem into a workflow improvement |

The package includes product, ai-shipping, agent-teams, agent-harness, app-stack
and work-humanizer workflows with their supporting files. Pi commands are
unqualified: if another installed skill owns the same name, disable that copy
in `pi config` or start a session that loads only the desired skill set.

Claude-specific features in examples and references are not Pi capabilities.
Use Pi tools or an explicitly configured equivalent; if a workflow requires
isolation, a fresh independent session, an unavailable external CLI or a
connector, report the unmet prerequisite rather than silently skipping it.
The independent-review skill describes a manual alternative to its optional
external CLI wrapper. Some skills include helper scripts; inspect them and
their prerequisites before invoking them.
