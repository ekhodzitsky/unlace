# Source and release policy

The owner authorized public source visibility on 2026-11-03 and the first
experimental crates.io publication of version 0.2.4 on 2026-11-04. Cargo restricts
publication to crates-io. Creating a source commit does not authorize another
package version, visibility change or release-binary upload.
The owner authorized manual GitHub Actions source verification on 2026-11-03.
The workflow is manually dispatched and does not publish packages or artifacts.
Automatic and scheduled triggers require a separate owner decision.

Use SemVer. Before 1.0, incompatible public API changes increment the minor
version; compatible changes increment the patch version when a source milestone
is cut. Accumulate related work under Unreleased instead of cutting a release
for every commit. Keep Cargo.toml, Cargo.lock, documentation and examples aligned.
The current source milestone is 0.2.5. The [changelog](../CHANGELOG.md)
records earlier source milestones and migration details; their original dates
do not become registry publication dates. First publication of the unchanged
0.2.4 API does not require an artificial version bump.
Documentation and qualification-only work accumulate under Unreleased without
an automatic source-version bump. Do not tag or advertise a public release
without a deliberate owner decision. A source version does not establish
production readiness.

English Conventional Commit messages describe the delivered change. Backlog
identifiers, raw research, private operational data and generated output stay
out of commits and packages, including public Git history. The owner selected the MIT
license, recorded in LICENSE and Cargo metadata.
Repository visibility is now public by separate owner authorization. The license
choice alone does not authorize package publication. The separate owner request
on 2026-11-04 authorizes the first 0.2.4 crates.io publication.

As of 2026-11-03, local and remote Git release tags and GitHub Releases are empty.
The 0.2.4 source version and dated changelog entry do not imply a v0.2.4 tag.
A metadata or tag audit does not authorize creating a release; keep publication
separate from source commits and the owner-authorized public repository visibility.

The first experimental [crates.io package 0.2.4](https://crates.io/crates/unlace/0.2.4)
was published on 2026-11-04 from commit
`db65b55f950caccf74bd1cc9c0705a20af7838a0`. Its downloaded archive matches the
verified candidate. The earlier 2026-11-02 entry remains the source-milestone
date; it is not the registry publication date. No Git release tag or GitHub
Release was created. The owner authorized the next experimental package, 0.2.5, on 2026-12-07. Future publications require a new owner instruction.

Version 0.2.5 was published on 2026-12-07. See [publication verification](verification.md#unlace-025) for the source and archive identity.
