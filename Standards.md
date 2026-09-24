# Standards

Glass uses two public specifications.

- Commits: [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
- Versions: [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html)

The current version is **0.2.0**. `0.0.1` was the initial scaffold. `0.1.0` reads the installed FIFOs and writes a PPM. `0.2.0` uploads that frame when `DISPLAY` is set. `--headless` skips the window. The number is `workspace.package.version` in the code repository. Every crate and both binaries share that one number. Nothing is published to a crate registry.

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
| `0.1.0` | First usable player: it reads the installed FIFO and produces a scene. |
| `0.2.0` | The frame is uploaded with SDL2 on `DISPLAY=:0`. |
| `0.y.0` | A breaking change after `0.1.0`, or a new usable slice. |
| `0.y.z` | A fix that does not break the scene or the FIFO reader. |
| `1.0.0` | The FIFO records, the `Scene`, and the player binary behavior are frozen for the plugin. |

Before `1.0.0`, incompatible changes bump the minor number once the project has left `0.0.z`. They do not bump the major number. That is Semantic Versioning rule 4: major version zero is initial development.

`CHANGELOG.md` has one section per version. The section heading is the date of the tag, `## [0.0.1] - 2026-09-24`.
