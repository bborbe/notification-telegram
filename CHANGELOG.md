# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- chore: update github.com/bborbe/cqrs to v0.6.22, github.com/bborbe/errors to v1.7.5, github.com/bborbe/http to v1.29.4, github.com/bborbe/kafka to v1.31.1, github.com/bborbe/kv to v1.21.35, github.com/bborbe/notification to v0.7.16, github.com/bborbe/run to v1.13.4, github.com/bborbe/sentry to v1.11.5, github.com/bborbe/service to v1.12.6, github.com/bborbe/time to v1.27.34, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7

## v0.5.3

- chore: update go module dependencies

## v0.5.2

- chore: update Go to 1.27.5 and github.com/bborbe/errors to v1.7.2, github.com/bborbe/http to v1.29.1, github.com/bborbe/notification to v0.7.14, github.com/bborbe/run to v1.13.1, github.com/bborbe/sentry to v1.11.2, github.com/bborbe/service to v1.12.3, github.com/onsi/ginkgo/v2 to v2.36.0, github.com/onsi/gomega to v1.45.0

## v0.5.1

- chore: update github.com/bborbe/cqrs to v0.6.19, github.com/bborbe/http to v1.28.3, github.com/bborbe/kafka to v1.30.5, github.com/bborbe/kv to v1.21.32, github.com/bborbe/time to v1.27.31, github.com/onsi/ginkgo/v2 to v2.35.0

## v0.5.0

- feat: consume the shared cluster build script instead of a vendored copy — `hack/build-cluster.sh` is gone and `Makefile.docker` fetches `build-cluster.sh` and `build-job.yaml` from `bborbe/coding` into `.build-scripts/` at build time, so a change to the build path is one PR there instead of one PR in every repo. `hack/cluster-alias.sh` stays vendored (the parse-time `BUILD_TARGET` probe sources it) and is copied into the fetch dir, so the probe and the build cannot resolve different aliases. The recipe prints the fetched script's `sha256sum` so a build can be traced to the exact script revision that ran it, and `PUSH` is now a make variable (`PUSH=false make build …`). Task: 81f18fc5-f22f-45b5-8dd3-1d20675bed77

## v0.4.6

- chore: update github.com/bborbe/cqrs to v0.6.17, github.com/bborbe/errors to v1.7.1, github.com/bborbe/http to v1.28.0, github.com/bborbe/kafka to v1.30.3, github.com/bborbe/kv to v1.21.31, github.com/bborbe/notification to v0.7.13, github.com/bborbe/run to v1.13.0, github.com/bborbe/sentry to v1.11.1, github.com/bborbe/service to v1.12.2, github.com/bborbe/time to v1.27.29

## v0.4.5

- chore: remove 24 stale vulnerability ignore IDs
- ci: install Trivy from a pinned, checksum-verified release tarball so the test job stops failing on the removed `apt-key` helper

## v0.4.4

- chore: update Go to 1.27.4 and github.com/bborbe/cqrs to v0.6.16, github.com/bborbe/http to v1.26.34, github.com/bborbe/kafka to v1.29.14, github.com/bborbe/kv to v1.21.29, github.com/bborbe/notification to v0.7.12, github.com/bborbe/run to v1.11.11, github.com/bborbe/service to v1.11.3, github.com/bborbe/time to v1.27.28

## v0.4.3

- chore: track prompts/in-progress and specs/in-progress so the dark-factory worktree lane can save prompt metadata

## v0.4.2

- chore: update github.com/bborbe/http to v1.26.33, github.com/bborbe/kafka to v1.29.12, github.com/bborbe/time to v1.27.26

## v0.4.1

- chore(dark-factory): worktree workflow with PR delivery

## v0.4.0

- feat: build the image on a cluster — `make build BUILD_TARGET=<sun|nukedev|nukeprod>` renders `hack/build-job.yaml` and runs it as a Job, pushing `docker.io/bborbe/notification-telegram`; the local arm is unchanged

## v0.3.9

- chore: restate the do-not-merge contract in the gate workflow

## v0.3.8

- chore: update github.com/bborbe/cqrs to v0.6.15, github.com/bborbe/errors to v1.6.6, github.com/bborbe/http to v1.26.32, github.com/bborbe/kafka to v1.29.11, github.com/bborbe/kv to v1.21.28, github.com/bborbe/notification to v0.7.11, github.com/bborbe/run to v1.11.10, github.com/bborbe/sentry to v1.10.7, github.com/bborbe/service to v1.11.2, github.com/bborbe/time to v1.27.25, github.com/onsi/ginkgo/v2 to v2.34.0

## v0.3.7

- chore: update Go to 1.27.3 and github.com/bborbe/kafka to v1.28.4, github.com/bborbe/notification to v0.7.3, github.com/bborbe/sentry to v1.10.5, github.com/bborbe/service to v1.11.0, github.com/bborbe/time to v1.27.17

## v0.3.6

- chore: update github.com/bborbe/http to v1.26.30

## v0.3.5

- chore: update github.com/bborbe/http to v1.26.29, github.com/bborbe/kafka to v1.27.1, github.com/bborbe/kv to v1.21.18, github.com/bborbe/service to v1.10.16

## v0.3.4

- chore: update Go to 1.27.2 and github.com/bborbe/cqrs to v0.6.12, github.com/bborbe/errors to v1.6.3, github.com/bborbe/http to v1.26.28, github.com/bborbe/kafka to v1.27.0, github.com/bborbe/kv to v1.21.17, github.com/bborbe/notification to v0.7.2, github.com/bborbe/run to v1.11.2, github.com/bborbe/sentry to v1.10.4, github.com/bborbe/service to v1.10.15, github.com/bborbe/time to v1.27.16, github.com/onsi/ginkgo/v2 to v2.33.1

## v0.3.3

- fix: bump `osv-scanner` to v2.6.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. Where `golang.org/x/net` is older than v0.60.0 it is raised to v0.60.0, clearing `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.

## v0.3.2

- chore: update github.com/onsi/ginkgo/v2 to v2.33.0, github.com/onsi/gomega to v1.44.0, github.com/prometheus/client_golang to v1.25.0

## v0.3.1

- fix: Remove the `text_link` entity that v0.3.0 attached to an `obsidian://` deeplink. The Telegram Bot API accepts only `http`, `https` and `tg://` in an entity URL and answers any other scheme with `400 … entity URL … is invalid: Unsupported URL protocol`, which fails the entire message rather than degrading it — so v0.3.0 did not make the deeplink tappable, it stopped escalations being delivered at all. Messages now carry no `entities` field, and `pkg/message-sender_test.go` guards the wire payload against an entity URL whose scheme the Bot API rejects.

## v0.3.0
- Attach a `text_link` entity for `obsidian://` deeplinks, so a delivered escalation link is tappable instead of plain text — Telegram auto-detects only http/https and does not recognise a custom scheme

## v0.2.0

- feat: add `TELEGRAM_BOT`, naming the bot this instance serves. The send executor skips any command naming a different bot, returning `cdb.ErrCommandObjectSkipped` so the skip publishes neither a Success the instance never performed nor a Failure for every message belonging to the other bot. Empty (the default) serves commands that carry no bot, so a single-instance deployment is unchanged.
- feat: bump `github.com/bborbe/notification` to v0.7.0 for the `Bot` field on `SendCommand`.
- docs: correct `CreateCommandConsumer`'s doc comment, which claimed a consumer group is derived from the schema. There is none — offsets are tracked per instance, so every instance reads every message, which is why the bot filter is what keeps two instances from both delivering.

## v0.1.1

- fix: bump github.com/bborbe/notification to v0.6.1, which binds the notification controller's initiator to the telegram role. Without it the deployed service rejected every send command — `permissions([discord.send]) does not contains any of permissions([telegram.send telegram.admin])` — so the handler routed the notification correctly and the delivery never happened.

## v0.1.0

- feat: consume the telegram send command and deliver via the Telegram Bot API, logging the accepted `message_id` and chat id
