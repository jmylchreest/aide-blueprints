# Personal aide blueprints

My personal preferences for projects that use [aide](https://github.com/jmylchreest/aide).

The `jmylchreest-writing` blueprint covers READMEs, documentation, commit messages, pull request descriptions, release notes, code comments and explanations. It favours natural language, complete sentences and succinct meaning. It avoids em dashes, filler and inflated claims.

The `jmylchreest-dependencies` blueprint requires upstream migration guidance review for major and pre-1.0 minor dependency upgrades, with impact assessment and focused validation. Review is recommended for other minor upgrades and required when release notes indicate breaking, security-sensitive, runtime or default-behaviour changes.

The `jmylchreest-worktrees` blueprint places Git worktrees at `../worktrees/<project>/<feature-branch-name>` relative to the main checkout unless a different location is explicitly specified.

The opt-in `jmylchreest-rust` bundle covers smaller dev builds with workspace debug info, one integration test binary per package by default, isolated Cargo build state across worktrees and artifact cleanup tied to worktree teardown. Each Rust blueprint can also be imported individually.

## Import into a project

To import the general-purpose personal blueprints, run this from the project directory.

```sh
aide blueprint import --registry=https://raw.githubusercontent.com/jmylchreest/aide-blueprints/main jmylchreest-all
```

To import only the writing preferences, run

```sh
aide blueprint import --registry=https://raw.githubusercontent.com/jmylchreest/aide-blueprints/main jmylchreest-writing
```

To import the dependency upgrade instructions, run:

```sh
aide blueprint import --registry=https://raw.githubusercontent.com/jmylchreest/aide-blueprints/main jmylchreest-dependencies
```

To import the worktree preference, run

```sh
aide blueprint import --registry=https://raw.githubusercontent.com/jmylchreest/aide-blueprints/main jmylchreest-worktrees
```

To import the personal Rust preferences, run this from a Rust project.

```sh
aide blueprint import --registry=https://raw.githubusercontent.com/jmylchreest/aide-blueprints/main jmylchreest-rust
```

The bundle includes `jmylchreest-rust-dev-profile`, `jmylchreest-rust-integration-tests`, `jmylchreest-rust-worktree-builds` and `jmylchreest-rust-artifact-cleanup`. You can use any of those names in the import command to apply just that preference.

Add `--dry-run` to preview the decisions. These blueprints complement the standard blueprints shipped with aide and use distinct decision topics.

## Configure the registry

Merge this entry into `~/.aide/config/aide.json` for personal use, or `.aide/config/aide.json` for a project:

```json
{
  "blueprints": {
    "registries": [
      "https://raw.githubusercontent.com/jmylchreest/aide-blueprints/main"
    ]
  }
}
```

The upstream documentation describes this setting, but upstream `main` at `cec6efcf3c9137ec549803b7c342714fc3ccdb92` does not read it in the blueprint CLI. Use the explicit `--registry` command above until your aide version supports configured registries. The CLI also does not currently list remote blueprints.

Registering a source does not automatically import its decisions. Import the blueprint into each project where you want these preferences applied.

## Update preferences

Edit the relevant blueprint JSON file, increase its semantic version and commit the change. Run the import command again in each project to apply updates. Aide preserves decisions set by the user or another blueprint unless you explicitly pass `--force`.

Blueprints use aide's [blueprint schema](https://github.com/jmylchreest/aide/blob/main/docs/docs/features/blueprints.md). Keep new personal blueprint names and decision topics distinct from those shipped upstream.
