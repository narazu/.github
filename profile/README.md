<p align="center">
  <a href="https://github.com/narazu/action">
    <img src="assets/narazu-logo.png" width="121" height="121" alt="Narazu">
  </a>
</p>

<h1 align="center">Narazu</h1>

<p align="center">
  Staged software releases from GitHub Actions, tracked in Linear.
</p>

<p align="center">
  <a href="https://github.com/narazu/documentation">Documentation</a> ·
  <a href="https://github.com/narazu/action">Source</a> ·
  <a href="https://github.com/narazu/action/discussions">Discussions</a> ·
  <a href="https://github.com/narazu/action/blob/main/CONTRIBUTING.md">Contributing</a>
</p>

---

Narazu (不成, "not promoted") is a release action for software. It starts as one release script,
split into separate actions you compose in your own workflows. They record each deployment of a
release, hold it back while it has a roadblock, and promote it to production when it's ready. Until
then, the release is narazu: not promoted.

- **Separate actions.** Use the steps you need, in the workflows you already have. Your workflows deploy; Narazu records.
- **Releases in stages.** A release is deployed to your environments, roadblocked and fixed, and promoted only when it's ready.
- **Versions from your commits.** Each release's version follows its Conventional Commits, and is tagged when it's promoted.
- **Works with Linear.** Releases and their stages are tracked where your team plans the work, and promoted releases are published to GitHub Releases too.
- **Open source** under the [MIT License](https://github.com/narazu/action/blob/main/LICENSE).

<h2 align="center">
  <a href="https://www.hilma.tech">
    <img src="assets/hilma-logo-card.svg" width="400" alt="Made by Hilma: tech for impact">
  </a>
</h2>

Narazu is created by [Hilma](https://www.hilma.tech), tech for impact: high-tech built for the
good of society. We build it in the open: issues, ideas and pull requests are welcome. Start with the
[contributing guide](https://github.com/narazu/action/blob/main/CONTRIBUTING.md).
