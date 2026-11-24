# Rewriter redesign: project context

The project is a redesign of Pharo's Rewriter tools (packages `NewTools-RewriterTools`, `NewTools-RewriterTools-Backend` and their `-Tests`). Related code is `StChangesBrowserPresenter` (Refactoring-UI) and the scope presenters (`ScopesPresenter`, `ScopeNodesPresenter`, `ScopesManager`, packages NewTools-Scopes*).

## How the work is done

- An agent implements the redesign; the user reviews the agent's changes in the image (the `pharo-review` skill: Obscure Code Reviewer, then the user's comments are worked through one at a time). Work in reviewable batches, one phase step at a time.
- The work lives on the `new-rewriter` branch of the user's NewTools fork. This folder (`rewriter-docs/`) is temporary: it is deleted when the implementation is finished, before merging.
- **The tests are the documentation.** Every decision below that has behaviour must end up covered by a test, so nothing is lost when these docs are deleted. No other docs are added to the repository.

## Where things are

- `rewriter-redesign-implementation.md` (next to this file): the implementation guide. It covers phases, structure, key APIs and known pitfalls.
- `rewriter-agent-plan.md` (next to this file): the step-by-step plan for building it with an agent, with what the user reviews at each step. **Follow it in order.**
- `rewriter-mockup.html` (next to this file): the interactive mockup. Its **Spec today** view is the design to build; **Ideal** needs Spec improvements.

## Decisions (all agreed with the user, Nov 2026)

1. One window, **Rewriter** (world menu: Browsing → Rewriter), 1000×600, with one shared rule (`StRewriterRuleHolder`). It replaces the Rule Editor, Expression Finder, Match Tool, Rule Loader and Occurrences windows.
2. Playground-style toolbar: Match (Cmd+Enter) · Find (shortcut still to choose: Cmd+F is the editor's find and Shift+Cmd+F formats code) · Transform (Cmd+T) | Scope ▾ | Load rule ▾ | Help. No Save rule (there is no backend for it).
3. Scope is chosen once, in a toolbar menu button: "Whole image" or "Packages & classes…", which opens the Rewriter's own `StRewriterScopeSelectorPresenter`. Its label shows the scope.
4. Left pane (40%): Expression / Method choice (radio buttons today, a segmented switch in Ideal), then Search for over Replace with, with syntax highlighting. Validated as you type. On error, show the message and offer "Switch to Method/Expression"; never switch automatically. Match, Find and Transform are disabled while the rule is invalid.
5. Right pane, a notebook with three tabs:
   - **Match**: test code, then matches | bindings, then a rewritten preview.
   - **Occurrences**: package → class → method tree with counts, plus a read-only code preview with the match highlighted; double-click browses.
   - **Changes**: an embedded `StChangesBrowserPresenter`.
6. Cheat-sheet column removed. Its hint goes in the status bar, and Help opens the syntax help in its own window.
7. Load rule is a toolbar popover (`StRewriterRulesTableSelectorPresenter`). It loads the rule in place and opens no new windows.
8. Changes tab: "N changes in M methods", **Select all / none as two links** (`SpLinkPresenter` with `action:`; the user's choice), "Apply selected (k)", then "Applied k · Undo". No "1–2 minutes" confirm: Transform (and Find) show progress with a **Cancel** button in the status bar, which needs the computation in a background process.
9. Ideal-only (needs Spec work): segmented control, tri-state checkbox (also as a tree column), primary button style.

## Roadmap (the user's order)

1. **Rewriter window**, embedding `StChangesBrowserPresenter` with only the changes needed to embed it.
2. **Changes browser redesign** in `StChangesBrowserPresenter`: cascading checkboxes, apply on checked leaves (today `pickedChanges` only looks at roots), side-by-side diff that follows the selection, Undo. Iceberg uses it too.
3. **Scope selectors**: improve the refactoring scope presenters (the user finds them ugly), then unify them with `StRewriterScopeSelectorPresenter`.

## Findings worth remembering

- Before the redesign, windows shared no model. Commands copied lhs/rhs text into new windows (`StRewriterOpen*Command`). The same panels (Search for, cheat sheet, method checkbox) were instantiated in several windows, which is where the duplicate buttons came from.
- `OCParser class>>parse…:onError:` still signals after calling the block. For live validation use `parseFaultyExpression:` / `parseFaultyMethod:` and `isFaulty`.
- `SpToolbarMenuButtonPresenter>>menu:` is deprecated: use `actions:`. `SpPresenter>>bindKeyCombination:toAction:` is marked as deprecated in favor of actions.
- `SpToolbarPopoverButtonPresenter` works today; see `ScopesPresenter>>toolbarButtons`. The popover content's `owner` is the popover, so `self owner dismiss` closes it.
- Window shortcuts: `self window actions: aCommandGroup` (see `IceTipRepositoriesBrowser>>refreshCommands`). Enable state: `group allCommands do: #updateEnableStatus` (see `StDebugger>>updateToolbar`).
- A Rewriter transform's changes show as a flat list of method changes (`ReCompositeChange>>changesToDisplayIn:` flattens), so root-only `pickedChanges` is fine in phase 1.
- Text underline/highlight: `SpTextPresenterDecorator` plus `addTextSegmentDecoration:` (NewTools-SpTextPresenterDecorators).
