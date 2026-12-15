# <img src="assets/logo.svg" alt="" width="36" align="middle"> Sociable TDD

**Test what users see.** The app received the photo title “Lake”. Did it reach the screen?

**Sociable TDD** is a test-driven development skill for any coding agent. It tests one observable behavior at a time, letting real components work together wherever they’re fast and reliable.

[`Install`](#install-in-60-seconds) · [`Try a prompt`](#try-a-prompt) · [Compare tests](#same-photo-two-tests) · [Agent conversation](#what-your-agent-will-do)

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/photo-flow.svg#still">
  <img src="assets/photo-flow.svg" width="100%" alt="Opening the photo should show Lake. The test fails on N/A, passes when the label shows Lake, and still passes after refactoring.">
</picture>

[Define Behavior](skills/define-behavior/SKILL.md) asks what the screen should show, then hands the agreed scenario to [Sociable TDD](skills/sociable-tdd/SKILL.md) in the same session. Your agent shows how the same test fails on `N/A`, passes on `Lake` and stays green after cleanup.

<details>
<summary>How the agent repeats the cycle for each behavior</summary>

```mermaid
flowchart LR
    accTitle: Fixing the photo title with Sociable TDD
    accDescr: Start with the agreed title, Lake. After Refactor, return to Red for the next agreed behavior.
    D("Define<br/>Behavior") --> R("Red<br/>N/A")
    R --> G("Green<br/>Lake")
    G --> F("Refactor<br/>Still Lake")
    F -->|Next case| R
    style R stroke:#d94b60,stroke-width:2px
    style G stroke:#168c65,stroke-width:2px
    style F stroke:#5080dd,stroke-width:2px
```

The agent writes a test expecting “Lake” and sees it fail on “N/A” (**Red**). It makes the smallest correct fix and reruns the tests (**Green**). After any cleanup, it reruns the same tests unchanged (**Refactor**).

</details>

## Same photo, two tests

The first test replaces the service and presenter with **spies** that record calls. The [sociable test](#what-makes-a-test-sociable) keeps the real service and the presenter that updates the screen. A **stub** supplies a fixed network reply.

| Before · [Check the call](examples/PhotoApp/MockistStyleApp/Tests/PhotoDetailsViewControllerTests.swift) | After · [Check the screen](examples/PhotoApp/ClassicStyleApp/Tests/PhotoDetailsViewControllerTests.swift) |
| --- | --- |
| `spy(service)`<br>`spy(presenter)` | `stubGET(id: 2, title: "Lake")` |
| `openPhoto(2)`<br>`reply("Lake")` | `openPhoto(2)` |
| `assert "Lake" in presenter.calls` | `assert "Lake" in screen.labels` |

In this pseudocode, “Lake” can appear only in the [title label](examples/PhotoApp/Common/Sources/DetailsView.swift). Force that label to show `N/A` and **the screen test fails while the call test passes**. The spy-based suite catches the bug in a [separate presenter test](examples/PhotoApp/MockistStyleApp/Tests/PhotoPresenterTests.swift).

[Pass a whole photo instead of a title](skills/sociable-tdd/references/photo-app.md) and both spies need to change. The screen test stays the same.

<details>
<summary>Reproduce the missing title in the Swift demo</summary>

1. In a temporary copy of this repository, open [ExampleApp.xcodeproj](examples/PhotoApp/ExampleApp.xcodeproj/) in Xcode 27.2. Select an iOS Simulator and run both schemes with Command-U, one at a time. Start with passing tests.
2. In both the [classic presenter](examples/PhotoApp/ClassicStyleApp/Sources/PhotoPresenter.swift) and [mockist presenter](examples/PhotoApp/MockistStyleApp/Sources/PhotoPresenter.swift), replace `view.titleLabel.text = photoTitle` with `view.titleLabel.text = "N/A"`. Rerun both schemes.
3. In `ClassicStyleApp`, expect `openingThePhotoDisplaysItsTitle` to fail. In `MockistStyleApp`, expect `openingThePhotoForwardsItsTitleToThePresenter` to pass. Its spy never runs the broken presenter. Expect `presentingATitleDisplaysItInTheView` to fail.

The Swift tests use “Given photo title” and different photo IDs. The table uses “Lake” and ID 2 in both columns for comparison.

</details>

## Install in 60 seconds

For [agents supported by the Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/agents.md), run this in Bash or Zsh from your **project root**. The one-minute target assumes Git and Node.js 22.20+ are installed. Download times vary.

```sh
npx skills add \
 mateuszszklarek/sociable-tdd-skill \
 -s define-behavior sociable-tdd -p
```

Select your agent if prompted. Once the CLI lists both skills as installed, **start a fresh session** in that project.

**No built-in skill support?** Copy the [skills/](skills/) folder into your project and ask your agent to read both `SKILL.md` files. If it can't read project files, paste the [Define Behavior](skills/define-behavior/SKILL.md) and [Sociable TDD](skills/sociable-tdd/SKILL.md) instructions into the conversation.

<details>
<summary>Install for a specific agent or copy the skills manually</summary>

To target one agent, append its flag to the command above. For manual installation, copy [define-behavior](skills/define-behavior/) and [sociable-tdd](skills/sociable-tdd/) into the project directory for your agent. Keep both folders intact, including licenses and references.

| Agent | CLI flag | Project directory |
| --- | --- | --- |
| Claude Code | `-a claude-code` | `.claude/skills/` |
| Codex | `-a codex` | `.agents/skills/` |
| Cursor | `-a cursor` | `.agents/skills/` |

</details>

### Try a prompt

Replace the bracketed text with a bug in your project.

```text
Use Define Behavior to clarify
this bug and Sociable TDD to fix it.
When I [action], I see [result].
I expected [desired result].
```

<details>
<summary>Feature · Show a photo title</summary>

```text
When I open a photo, show the title
returned by the API.

Use Define Behavior to clarify what
to show if the photo is missing.
Then use Sociable TDD to implement
the agreed behavior.
```

</details>

<details>
<summary>Bug fix · Persist a renamed draft</summary>

```text
I rename "First draft" to
"Final draft" and save it. When I
reopen it, I see "First draft".
I expect "Final draft".

Use Sociable TDD to reproduce the bug
in a failing test, fix it and show me
the passing rerun.
```

</details>

<details>
<summary>Refactor · Pass the photo to the presenter</summary>

```text
Use Sociable TDD to refactor the
photo flow in ClassicStyleApp.
Pass the decoded Photo object to
the presenter.

Opening a photo should still show
the title returned by the API.
Confirm the screen test passes
before the change, then rerun it
unchanged afterward.
```

</details>

Already agreed on behavior and scope? Start directly with Sociable TDD. In Codex, use `$define-behavior` or `$sociable-tdd`. In Claude Code, use `/define-behavior` or `/sociable-tdd`.

## What your agent will do

Example conversation for the photo app above.

> **You** Use Define Behavior to fix this bug. When I open a photo, I see “N/A” where its title should be.
>
> **Agent** Should I change what happens when the photo is missing too?
>
> **You** No. Only fix photos that have a title.
>
> **Define Behavior** Given photo 2 titled “Lake”, opening it should show “Lake”. Leave missing and untitled photos unchanged.
>
> **Red** I used a fixed network reply to test the screen offline. Expected “Lake” in the visible labels, got “N/A”.
>
> **Green** I set the label to the returned title. The same check and related tests passed on rerun.
>
> **Refactor** I passed the whole photo to the presenter. The same screen test still passes. I haven’t checked the running app manually.

Your agent handles routine coding choices. If a new question affects behavior or scope, it pauses that work and asks you.

## What does “write tests first” leave open?

The prompt sets the order. The skill also guides test design and verification.

| Decision | Sociable TDD |
| --- | --- |
| What to test | One behavior through an interface the user or caller already uses. |
| What to replace | Keep fast, reliable components real. Replace the smallest part that slows tests down, makes them flaky or leaks state between tests. |
| What to report | Show what failed and what passed. Explain what you tested, what you replaced and why, and what remains unchecked. |

**Use it** for features, fixes and refactors. When behavior should stay the same, start with passing tests, adding coverage if needed, and rerun them after the refactor.

**Skip the loop** for a [one-off experiment](skills/sociable-tdd/references/choosing-tests.md). If you need to check a real provider's response, use a separate integration test against that provider.

## FAQ

<details>
<summary>What if the first test passes or cannot run?</summary>

The agent checks whether the behavior already works or the test missed the bug. A build error doesn't count as Red. The agent fixes setup issues and retries, then reports any checks it couldn't complete.

</details>

<details>
<summary>Can the agent use mocks?</summary>

Yes. The photo test uses a [test double](skills/sociable-tdd/references/workflow.md#test-doubles) to supply JSON without contacting a server. Check a call directly when the call is part of the promise, such as publishing an event exactly once.

</details>

<details>
<summary>Can I just clarify a feature?</summary>

Ask Define Behavior for scenarios only. You get a handoff you can use later, with the starting conditions, action and expected result for each case.

</details>

## What makes a test sociable?

A **sociable unit test** exercises one behavior with real collaborators. In the [photo app](#same-photo-two-tests), the controller, service, decoder, presenter and view work together. One test checks whether opening a photo displays its title.

The test still runs independently. A [test double](skills/sociable-tdd/references/workflow.md#test-doubles) can stand in for a dependency that makes tests slow, unreliable or hard to isolate from each other. Here, a [URL session stub](examples/PhotoApp/Common/Tests/URLSessionStub.swift) supplies the JSON so the test can run offline.

### The Chicago and London schools of TDD

*Sociable* and *solitary* describe individual tests. The two schools differ in how they typically test code that depends on other components.

| | Classic style | Mockist style |
| --- | --- | --- |
| Also called | Classical TDD, Chicago school or Detroit school | London school |
| Typical test | **Sociable** | **Solitary** |
| Setup | Keep real collaborators when they run quickly and predictably. | Use test doubles to isolate the unit under test. |
| Typical check | An observable outcome | An expected interaction |
| Photo example | Did the title appear on screen? | Did the controller send the title to the presenter? |

Sociable TDD follows the classic style. It also checks interactions when the interaction itself is part of the promised behavior, such as publishing an event exactly once.

[Fowler on sociable and solitary tests](https://martinfowler.com/bliki/UnitTest.html) · [Fowler on classical and mockist TDD](https://martinfowler.com/articles/mocksArentStubs.html) · [Cooper on the London and Chicago schools](https://www.youtube.com/watch?v=vOO3hulIcsY&t=178s)

## Further reading

- Ian Cooper’s [TDD, Where Did It All Go Wrong?](https://www.youtube.com/watch?v=EZ05e7EMOLM) and [TDD Revisited](https://www.youtube.com/watch?v=vOO3hulIcsY)
- Kent Beck’s [Canon TDD](https://newsletter.kentbeck.com/p/canon-tdd)
- Martin Fowler’s [Unit Test](https://martinfowler.com/bliki/UnitTest.html) and [Test Double](https://martinfowler.com/bliki/TestDouble.html)

## Contributing

Open an issue or pull request with the prompt, what you expected and what the agent did. Include a small example if you can.

## License

[Apache License 2.0](LICENSE) · Copyright © 2026 Mateusz Szklarek · [Changelog](CHANGELOG.md)
