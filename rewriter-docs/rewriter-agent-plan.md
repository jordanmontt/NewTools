# Rewriter redesign — plan for building it with an agent

An agent writes the code through Pharo MCP; you review each step in the image before it moves on. The steps are small on purpose, so each review stays readable. Read with [`rewriter-redesign-implementation.md`](rewriter-redesign-implementation.md) (the how) and [`rewriter-mockup.html`](rewriter-mockup.html) (the what, **Spec today** view).

Starting point (2026-11-24): branch `new-rewriter` of the NewTools fork, image clean apart from these docs, **45/45** Rewriter tests green.

## Starting a session

Start the coding session in the image folder (`/Users/sebas/Documents/PharoCliImages/rewriter`), where `.mcp.json` connects the Pharo MCP server (port 4000). Add the NewTools checkout as a second folder if you want the agent to see these docs directly. A first prompt that works:

> Use the `pharo` skill. Read `rewriter-docs/rewriter-redesign-context.md`, then the implementation guide and this plan, in the NewTools checkout. Do step N of the plan, then stop for my review.

One session per step is fine. The docs carry everything a new session needs.

## The loop for every step

1. **Tests first.** The agent writes the step's tests (they are the documentation that stays) and runs them red.
2. **Code** through MCP until the step's tests and the whole Rewriter suite are green (`NewTools-RewriterTools-Tests`, `NewTools-RewriterTools-Backend-Tests`). From step 8 on, also `Refactoring-UI` tests.
3. **Critiques**: `critique_run` on the classes touched. The agent fixes what's real and says what it left and why.
4. **Review**: the agent opens the changes with the `pharo-review` skill (Obscure Code Reviewer). You review, copy your comments as Markdown, and the agent works through them one at a time.
5. **Try it**: open the window and click through the step's "Try" line, comparing with the mockup.
6. **Commit** when you say so. `repository_commit` on `NewTools` exports the packages and commits **everything git sees**, these docs included. If you want docs changes in separate commits, commit before you edit the docs.

The agent stops at the end of each step and does not start the next one on its own.

## Phase 1 — the Rewriter window

The old windows stay working until step 10, so every intermediate commit is usable.

### Step 1 — Skeleton window and shared rule

- New `StRewriterPresenter`: window "Rewriter", 1000@600, world menu Browsing → Rewriter. Layout: an empty toolbar, rule pane | notebook (40%), status bar with the syntax hint.
- `StRewriterRulePanePresenter`: Expression/Method radios, Search for and Replace with editors with highlighting on, writing into one `StRewriterRuleHolder`.
- Notebook with Match / Occurrences / Changes pages, each showing its empty-state label.
- **Tests:** passes `StRewriterAbstractToolTest`; editing the editors and radios updates the holder; setting the rule updates the editors and radios; the three pages exist with their empty states.
- **Review:** the class split (presenter / rule pane / tab presenters) and how the holder is shared. This shapes everything after it.
- **Try:** open it from the world menu; resize; compare the layout with the mockup.

### Step 2 — Live validation

- Faulty parse on every change in the selected mode. Error label plus underline (`SpTextPresenterDecorator`), and the "Switch to Method/Expression" offer when the other mode parses. Never switch by itself.
- Expose a `isRuleValid` (or similar) for the commands.
- **Tests:** valid expression; invalid in Expression mode but valid as a method, which offers the switch; the switch button changes mode and clears the error; invalid in both modes, no offer; an empty replacement is allowed.
- **Review:** where the validation lives and that it never parses with the signalling `onError:` API.
- **Try:** type a method pattern in Expression mode.

### Step 3 — Toolbar and shortcuts

- Commands (`StCommand` subclasses, Playground style): Match, Find, Transform, Help, with `order`. At this step Match/Find/Transform only bring their page to the front. Help opens `StRewriterHelpBrowserPresenter`.
- `self window actions:` with the same group; `updateEnableStatus` after each validation so Match/Find/Transform are disabled while the rule is invalid.
- **Decide here:** the Find shortcut (Cmd+F and Shift+Cmd+F are taken). The agent proposes free combinations, checked against the keymaps; you choose.
- **Tests:** command order and names; disabled while invalid, enabled when valid; each command selects its page.
- **Review:** command classes vs the old `StRewriter*Command`s (reuse names or not), and the toolbar's display mode.
- **Try:** shortcuts with the focus in each editor.

### Step 4 — Match tab

- Move the Match Tool's content in: test code, matches | bindings, selection highlighting. Add the rewritten preview (`RBParseTreeRewriter` + `executeTree:`), hidden when there's no replacement.
- Match command (Cmd+Enter) runs it.
- **Tests:** move `StRewriterMatchToolPresenterTest` over and adapt it; preview content; preview hidden without rhs; method-mode matching.
- **Review:** what was copied from the Match Tool and what was dropped.
- **Try:** the default rule and a couple of your own.

### Step 5 — Load rule popover

- Toolbar popover button whose content is `StRewriterRulesTableSelectorPresenter`. Add `whenRuleChosenDo:` to it. Choosing a rule loads it (text and mode) and calls `self owner dismiss`.
- **Tests:** choosing a rule fills both editors and the mode in the same window, and nothing else opens.
- **Review:** the small API added to the table selector.
- **Try:** filter, pick, check the popover closes.

### Step 6 — Scope menu

- Toolbar menu button (`SpToolbarMenuButtonPresenter`, `actions:`): Whole image / Packages & classes…. The latter opens the Rewriter's `StRewriterScopeSelectorPresenter` as a dialog, kept as one instance so the selection survives. The label shows the scope ("Scope: 2 packages, 14 classes").
- A scope object (or the presenter) answers the classes/methods for Find and Transform.
- **Tests:** label for Whole image and for a selection; the classes and methods answered for a small selection.
- **Review:** the scope abstraction, since phase 3 will replace what's behind it.
- **Try:** pick a scope, reopen the dialog, check it remembers.

### Step 7 — Occurrences tab (synchronous)

- Find runs `StRewriterRenrakuApplier` on the scope. Tree package → class → method with counts, a read-only preview with the match selected, double-click browses, a summary label, and the tab title count.
- Runs in the UI process for now; step 9 moves it to the background.
- **Tests:** on a test-only fixture class, the tree shape, counts, preview interval and summary text.
- **Review:** the grouping code and the fixture.
- **Try:** a rule with several hits in a small package.

### Step 8 — Changes tab (synchronous)

- Transform runs `StRewriterRBApplier` on the scope. Embed `StChangesBrowserPresenter` with additive changes only (`selectAll`, `selectNone`, a picked count). Action bar: "N changes in M methods", Select all / none as two `SpLinkPresenter`s, "Apply selected (k)", then "Applied k changes · Undo" (`undoLastRefactoring`).
- Remove the "1–2 minutes" confirm.
- **Tests:** on a fixture, the counts; Select all / none update k; Transform doesn't apply anything. Applying and undoing modify the image: decide in review whether to test them on a fixture class created and removed by the test, or to only try them by hand.
- **Review:** the diff to `StChangesBrowserPresenter` (Refactoring-UI, used by Iceberg). It must stay additive. Run the `Refactoring-UI` tests.
- **Try:** transform, uncheck some, apply, undo.

### Step 9 — Background work, progress and Cancel

- Find and Transform run in one background process owned by the window: progress in the status bar with Cancel, results back on the UI thread, Match/Find/Transform disabled while running, and the process stopped on Cancel or window close.
- **Tests:** Cancel stops it and leaves no extra process; closing the window during a run leaves none; results still arrive (use a small scope).
- **Review:** this is the riskiest step. Look at process ownership, how results reach the UI, and that nothing forks elsewhere.
- **Try:** Transform on the whole image, then Cancel; again, then close the window.

### Step 10 — Remove the old tools

- Delete the Rule Editor, Expression Finder, Match Tool, Rule Loader, Occurrences Browser, Cheat Sheet, Search for / Replace with panels, the `StRewriterOpen*` and `StRewriterApplyRule*` commands, the three old world-menu entries, and their tests (anything still useful was moved in earlier steps). All references are inside these packages (checked 2026-11-24).
- Keep `StRewriterHelpBrowserPresenter`, `StRewriterRulesTableSelectorPresenter`, `StRewriterScopeSelectorPresenter` and the Backend.
- Update class comments that describe the old tools.
- **Tests:** whole Rewriter suite green, and nothing refers to the deleted classes.
- **Review:** the removal list; that no behaviour went away without a test in the new tool.
- **Try:** a full session with the mockup next to it.

**End of phase 1:** check every decision in `rewriter-redesign-context.md` against a test. List anything not covered and decide whether it needs one.

## Phase 2 — Changes browser redesign (`StChangesBrowserPresenter`)

Separate steps, same loop. Run `Refactoring-UI` and Iceberg tests each time.

1. **Group by class** (roots are flat method changes today) and make the checkboxes cascade. `pickedChanges` answers the checked leaves.
2. **Move the action bar into it** (counts, Select all / none, Apply, Applied · Undo), keeping dialog mode for current users (Iceberg autofix). The Rewriter's wrapper becomes thin.
3. **Layout and diff**: tree | diff left-to-right; the diff follows the selection (`whenSelectionChangedDo:`), not activation. First check whether `SpDiffPresenter` / its Morphic adapter can show side by side.

## Phase 3 — Scope selector

1. Improve the refactoring scope presenters (`ScopesPresenter`, `ScopeNodesPresenter`); define what "better" means with you first, maybe with a mockup.
2. Replace `StRewriterScopeSelectorPresenter` with them. The Scope menu lists Whole image, the `ScopesManager` named scopes, "New scope from packages/classes…" and "Edit scopes…".

## At the very end

- Ideal-view Spec work (segmented control, tri-state checkbox, primary button style) is separate work in Spec, not part of these phases.
- Delete `rewriter-docs/` before the pull request: the tests are the documentation.
