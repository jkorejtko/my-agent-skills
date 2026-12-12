# Agent Dev Skills

Reusable skills for Codex, T3 Code, and Antigravity. Review architecture, test
quality, UX, security, and performance, plan a refactor, or coordinate an audit
across repositories.

## Custom skills

| Skill | When to use it |
| --- | --- |
| [vue-architecture-review](skills/vue-architecture-review/SKILL.md) | Review Vue or Nuxt component boundaries, composables, and state management. |
| [test-coverage-analysis](skills/test-coverage-analysis/SKILL.md) | Assess test quality and find important scenarios without coverage. |
| [performance-audit](skills/performance-audit/SKILL.md) | Identify and prioritize likely bottlenecks across frontend, SSR, caching, and backend for frontend. |
| [real-browser-audit](skills/real-browser-audit/SKILL.md) | Measure Lighthouse load metrics, interaction latency, and layout stability during actions such as hover and filtering. |
| [ux-audit](skills/ux-audit/SKILL.md) | Review user journeys, responsive layouts, keyboard and touch controls, and UI copy. |
| [minimalistic-design-audit](skills/minimalistic-design-audit/SKILL.md) | Use the squint test to identify competing actions and simplify screens while preserving the user journey. |
| [design-update](skills/design-update/SKILL.md) | Update, polish, or build web UI with a strict technical floor and anti-AI-slop rules while respecting the existing design system. |
| [security-audit](skills/security-audit/SKILL.md) | Review application code, API authorization, dependencies, and deployment configuration. |
| [master-refactor](skills/master-refactor/SKILL.md) | Revisit project goals, compare simpler architectures, and verify improvements on a representative workflow. |
| [legacy-refactor](skills/legacy-refactor/SKILL.md) | Refactor incrementally while preserving observable behavior. |
| [project-orchestrator](skills/project-orchestrator/SKILL.md) | Combine specialized skills for larger audits and coordinate work across repositories. |

The security audit methodology draws on
[Agentic Security Workspace](https://github.com/BleedingDev/agentic-security-workspace).
See the [attribution and MIT notice](skills/security-audit/references/upstream-license.md).

## TStack skills

The TStack submodule lives at `sources/tstack`. In a Git checkout, `skills/`
contains the custom skills and symbolic links to the TStack skills below. The
GitHub links open the [pinned TStack revision] directly upstream.

| Skill | When to use it | Dependency or limit |
| --- | --- | --- |
| [babysit-pr] | Follow PR checks and reviews. | Uses the T3 Code watcher or the Python-based `pr-wait` script. The script's default readiness mode expects Greptile or Macroscope. |
| [council] | Get feedback from three model providers. | Requires access to all three selected providers. |
| [file-pr] | Open a PR with a concise description. | Needs GitHub access and a published branch. |
| [full-send] | Finish, verify, and merge a PR. | Depends on Sol review and permission to publish and merge. |
| [full-stop] | Bring a PR to merge readiness for user handoff. | Depends on Sol review and permission to publish. |
| [leaving-pr-comments] | Attribute agent-written GitHub comments. | Posting requires authorization. |
| [modernize] | Reassess and rebase an older PR. | Updating a rebased PR branch requires a lease-protected force push. |
| [sol-loop] | Review changes iteratively with GPT Sol. | Requires Sol delegation. |
| [takeover] | Continue an existing PR, branch, or thread. | Needs access to the original work and any unpublished changes in scope. |

[pinned TStack revision]: https://github.com/t3dotgg/tstack/tree/1085050f3baed1ac724caa4a8166145fb2ac88af
[babysit-pr]: https://github.com/t3dotgg/tstack/tree/1085050f3baed1ac724caa4a8166145fb2ac88af/skills/babysit-pr
[council]: https://github.com/t3dotgg/tstack/tree/1085050f3baed1ac724caa4a8166145fb2ac88af/skills/council
[file-pr]: https://github.com/t3dotgg/tstack/tree/1085050f3baed1ac724caa4a8166145fb2ac88af/skills/file-pr
[full-send]: https://github.com/t3dotgg/tstack/tree/1085050f3baed1ac724caa4a8166145fb2ac88af/skills/full-send
[full-stop]: https://github.com/t3dotgg/tstack/tree/1085050f3baed1ac724caa4a8166145fb2ac88af/skills/full-stop
[leaving-pr-comments]: https://github.com/t3dotgg/tstack/tree/1085050f3baed1ac724caa4a8166145fb2ac88af/skills/leaving-pr-comments
[modernize]: https://github.com/t3dotgg/tstack/tree/1085050f3baed1ac724caa4a8166145fb2ac88af/skills/modernize
[sol-loop]: https://github.com/t3dotgg/tstack/tree/1085050f3baed1ac724caa4a8166145fb2ac88af/skills/sol-loop
[takeover]: https://github.com/t3dotgg/tstack/tree/1085050f3baed1ac724caa4a8166145fb2ac88af/skills/takeover

Repository and host permissions govern commits, pushes, comments, and merges
in these workflows. Apply the steps those permissions allow and report where
the workflow stops.

## Installation

Clone the repository including submodules:

    git clone --recurse-submodules https://github.com/jkorejtko/my-agent-skills.git

Run the installer:

    cd my-agent-skills
    ./install.sh

The installer creates links in `~/.agents/skills` and `~/.gemini/config/skills`.
It also initializes TStack in clones created without `--recurse-submodules`.
GitHub source ZIPs omit the TStack submodule contents.
Keep the checkout at the same path so the links continue to work.

Run `./install.sh --check` to check both installation directories without
creating links or initializing the submodule. A missing or unreadable
`SKILL.md` fails the check. Readable skills installed from elsewhere are
reported as external and preserved.

## Updating

After pulling library changes, rerun the installer. It syncs TStack to the
recorded revision and links any newly added skills.

    git pull
    ./install.sh

To update the pinned TStack revision as a maintainer:

    git submodule update --remote sources/tstack
    git -C sources/tstack rev-parse HEAD

Update the TStack links above to match the new commit, then stage
`sources/tstack` and `README.md` together.

## Feedback and contact

- [Report a bug or suggest a skill](https://github.com/jkorejtko/my-agent-skills/issues)
- [Personal website](https://www.korejtko.dev/)
- [Connect with me on LinkedIn](https://www.linkedin.com/in/ji%C5%99%C3%AD-korejtko-a21916107/)
