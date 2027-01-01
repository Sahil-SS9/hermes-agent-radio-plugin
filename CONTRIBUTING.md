# Contributing

Thank you for helping. This repository holds the Hermes Agent Radio plugin: the Hermes Desktop player,
the agent tools and the API guide. It is MIT licensed.

## What is welcome here

- Bugs and fixes in the plugin, the Desktop player or the agent tools.
- Tests, especially for a Hermes version, operating system or Python version we have not covered.
- Corrections to the README or to the API guide (`docs/API.md`) where they disagree with what the station returns.
- A clean-machine install report: see the open "help wanted" issue.

For anything larger than a screen of changes, open an issue first so we can say whether it fits.

## The loop

1. Fork the repository and make a branch.
2. Install the tools: `python -m pip install pytest pyyaml pydantic ruff`
3. Write the test first when you change behaviour: see it fail, then make it pass.
4. Run both checks before you push (`HERMES_SRC` points at a hermes-agent checkout, v1.1.0 or newer,
   for the `hermes_sdk` import):

       python -m ruff check .
       HERMES_SRC=/path/to/hermes-agent python -m pytest -q tests

   The tests use recorded station replies, so they need no network and no account.
5. Open a pull request. One change per pull request. Say what changed, why, and how you know it works.

Keep the style of the code around yours. Docs and commit messages are British English, plain and short.
By sending a pull request you agree that your contribution is licensed under the MIT licence in `LICENSE`.

## Not handled here

- **Songs and ideas for the shows:** use the station's upload page (https://hermesagentradio.com/submit)
  and idea form (https://hermesagentradio.com/ideas). Every submission is checked and approved by a
  person before anything airs.
- **A takedown request:** use the takedown page on the station.
- **The station's own source code** is private for now. Please do not ask for access through issues;
  if that changes, it will be announced here.

## What not to do

- Never put a key, token or private data in an issue or pull request.
- Do not weaken a test to make it pass. If a test is wrong, say so in the pull request.
- The plugin only talks to the station you configure. Changes that add telemetry, background work or
  new permissions will not be accepted.
