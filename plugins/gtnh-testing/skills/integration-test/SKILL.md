---
name: integration-test
description: Write, run or debug a Horizon-QA (HQA) integration test for a GTNH mod on Minecraft 1.7.10 - recipes, multiblock formation, EU use, inventories, sync, GUI behavior, regression tests for a bug fix. Use when asked for a GameTest or integration test, or when a change to machine or recipe behavior needs a check that runs in CI. For a one-off look at rendering or a GUI, use ingame-check instead. Pure Java logic belongs in a JUnit test under src/test.
---

# Integration test with Horizon-QA

Horizon-QA runs tests inside a real Minecraft server, or a real client for GUIs and input. This skill covers where things go in GTNH mods and the mistakes to avoid. The workflow and API are in the Horizon-QA docs.

## 1. Read the docs

Start with the AI assistant guide and follow its table. It is newer than some pinned versions, so take it from `master`:

```bash
gh api repos/GTNewHorizons/Horizon-QA/contents/docs/guide/ai-assistants.md -H 'Accept: application/vnd.github.raw'
```

The API changes between 0.x versions. Find the pinned one in `dependencies.gradle` (`com.github.GTNewHorizons:Horizon-QA:<version>:dev`) and read API pages at that tag. For recipes and multiblocks:

```bash
gh api "repos/GTNewHorizons/Horizon-QA/contents/docs/guide/gtnh-api.md?ref=<version>" -H 'Accept: application/vnd.github.raw'
```

A page or class missing at that tag is not available to the mod yet. Use what is there, or suggest a version bump.

If the mod has no Horizon-QA dependency, ask before adding it, then follow `docs/getting-started/mod-setup.md`.

## 2. Write the test

- Look for existing tests first (`grep -rl horizonqa src`) and copy their layout. GT5-Unofficial keeps them in `src/main/java/gttests/<system>/`, with structures in `src/main/resources/assets/gregtech/horizonqastructures/`.
- Supply inputs, power and fixtures. Never fake recipe matching, structure checks or output: those are what is being tested.
- Assert the exact output after `runRecipe()`. Finishing a recipe does not prove what it made. Check that the output is absent before the run.
- Address positions by label, and wait on state rather than a fixed number of ticks.
- Restore any global state the test changes, such as recipes, registries or config.
- Never invent structure files or tile NBT. Reuse an existing one, generate one with `GTStructureBuilder` if the pinned version has it, or ask the user to export one with the Horizon Wand.
- For a bug fix, confirm the test fails without the fix.

### Client tests

Use one only when the assertion needs a screen, player input or rendering. Otherwise write a server test.

- Single-client tests need Horizon-QA 0.15.3, and tests with several players need 0.15.5. Read `docs/guide/client-tests.md` or `docs/guide/multiplayer.md` at the pinned tag.
- Put single-client tests in a holder with `clientOnly = true`, so a dedicated server never loads client classes. Multiplayer tests go in a normal holder, with their client actions registered from the client proxy.
- Assert the resulting state. `capture` saves a screenshot but does not compare it with anything.
- Run them with the command from that page, not the `runServer` command below. It differs between versions.
- GTNH's shared CI workflow only starts `runServer`, so it does not run them. Tell the user they need a CI job of their own.

## 3. Run exactly that test

**This starts the mod's dev server in its normal run folder.** Ask the user before running it against a world they want to keep.

```bash
./gradlew runServer \
  --mcJvmArgs=-Dhorizonqa.mode=ci \
  --mcJvmArgs=-Dhorizonqa.selectionMode=exact \
  --mcJvmArgs=-Dhorizonqa.tests=<namespace>:<Holder>.<method> \
  --mcJvmArgs="-Dhorizonqa.reportDir=$PWD/build/horizonqa/<name>"
```

`selectionMode` is missing from older versions, including 0.15.2. Those ignore it and may also run tests whose ID starts with the same text, so check which IDs the report lists.

Each property needs its own `--mcJvmArgs`. A bare `-D` goes to Gradle and is ignored by the game. The server needs `eula.txt` accepted: leave that to the user.

## 4. Check the report

A green Gradle build is not proof that the test ran. In the report folder:

- `horizonqa-result.json`: the requested ID is in `tests` with `status` of `passed`, and `exitCode` is `0`.
- `TEST-horizonqa.xml`: the same case has no `<failure>`, `<error>` or `<skipped>`.

Exit code `1` is a failed test. `2` is a setup or reporting problem, so fix that before touching the assertion.

Report the exact test ID, the result and the report path. Say so if anything was skipped or not run.
