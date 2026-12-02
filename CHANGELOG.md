## [Unreleased]

### Added

- `gmux`: Add help message for gmux
- `gmux`: Add new command `update`
- `gmux`: Add new command `commit`
- `gmux`: Resolve each submodule's own default branch (auto-detected from its remote HEAD, overridable per-submodule via `modules` in config) instead of assuming the parent repo's default branch
- `gmux`: Command `show` lists active repos (repos or submodules whose task branch has commits not yet in the default branch) in a `repos` line
- `gmux`: Add option `ignore` to submodule entries in `modules` config to leave a submodule out of gmux completely (not cloned, skipped by all commands, and its pointer is never committed in the parent)

### Changed

### Fixed

- `gmux`: Refactor class Repo
- `gmux`: Minor fixes
- `gmux`: Fix exit code
- `gmux`: Fix fresh repo clone
- `gmux`: Switch back to task branch after command `update`
- `gmux`: Fix non-existing task branch

### Deleted
