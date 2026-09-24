# Standards

Glass uses two public specifications.

- Commits: [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
- Versions: [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html)

The current version is **0.4.1**. Further work stays on **0.4.z** until a cut is delivered for testing on a Volumio display. Do not open 0.5.0 for an internal step. The number is `workspace.package.version` in the code repository. Every crate and both binaries share that one number. Nothing is published to a crate registry.

A released version is also a git tag `v0.0.1` on the commit that carries that number, and a section in `CHANGELOG.md`.

## Commits

```text
<type>(<scope>): <description>

<body>

<footer>
```

The scope is optional. When present it is a station or a binary: `lead`, `intake`, `plot`, `expose`, `pane`, `glass`, `glass-remote`.

The description is imperative, lowercase, and has no trailing period.

| Type | Use |
| --- | --- |
| `feat` | New behavior on the line |
| `fix` | A correction to behavior that was already claimed |
| `docs` | Wiki or README only |
| `style` | Formatting only. No behavior change |
| `refactor` | A restructure that does not change behavior |
| `perf` | A faster path with the same result |
| `test` | Tests or recorded frames only |
| `build` | Cargo, toolchain, or dependencies |
| `ci` | Automation |
| `chore` | Anything else that does not belong above |
| `revert` | A revert of an earlier commit |

A breaking change uses `!` after the type or scope, and a `BREAKING CHANGE:` footer.

```text
feat(plot)!: replace bar height with a step count

BREAKING CHANGE: Scene.bar_height is removed. Scene.steps is the height.
```

While the version is `0.x`, a breaking change still uses that footer so the changelog can see it. The version number follows the rules below, not the `!` by itself.

## Versions

| Version | Meaning |
| --- | --- |
| `0.0.1` | Initial. The line exists. It does not read a FIFO or draw. |
| `0.0.z` | Further cuts while the line is still initial. Any change may break. Bump the patch for each cut that is tagged. |
| `0.4.0` | Theme background and the meter indicator. Not yet a delivered test. |
| `0.4.z` | Every further cut until a slice can be judged on a Volumio display. Do not open 0.5.0 for an internal step. |
| `0.5.0` | The first cut that is delivered for testing: the selected theme, live meters, on the glass. |
| `1.0.0` | The FIFO records, the `Scene`, and the player binary behavior are frozen for the plugin. |

Until that delivered test, the patch number moves. The minor number stays at 4.

`CHANGELOG.md` has one section per version. The section heading is the date of the tag, `## [0.0.1] - 2026-09-24`.
