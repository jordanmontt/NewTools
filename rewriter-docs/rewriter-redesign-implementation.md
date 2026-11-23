# Rewriter redesign — implementation guide

How to turn the three Rewriter windows (Rewrite Rule Editor, Expression Finder, Match Tool) into one **Rewriter** window. The design is in [`../rewriter-mockup.html`](../rewriter-mockup.html): open it in a browser and use the **Spec today** view, which is what Spec in this image can build. The **Ideal** view needs Spec improvements (listed at the end).

Everything below was checked in the Pharo 15 image through MCP. Class and selector names are real; where something still needs a quick test, it says so.

## Phases

1. **The Rewriter window** (this guide). It embeds `StChangesBrowserPresenter` with only the minimum changes needed to embed it, and it keeps the Rewriter's own scope selector.
2. **Changes browser redesign** (`StChangesBrowserPresenter`, Refactoring-UI; Iceberg uses it too): cascading checkboxes, Apply on checked methods, side-by-side diff that follows the selection, Undo. See [Phase 2](#phase-2--changes-browser-redesign).
3. **Scope selector unification**: improve the refactoring scope presenters (`ScopesPresenter`, `ScopeNodesPresenter`, `ScopesManager`) and merge them with `StRewriterScopeSelectorPresenter`.

## What exists today (and what to reuse)

| Piece | Class | Fate |
|---|---|---|
| Rule Editor window | `StRewriterRuleEditorPresenter` | replaced by the new presenter |
| Expression Finder window | `StRewriterExpressionFinderPresenter` | removed (it was the Rule Editor's Find, in its own window) |
| Match Tool window | `StRewriterMatchToolPresenter` | its content becomes the **Match** tab |
| Search for / Replace with panels | `StRewriterSearchForPanelPresenter`, `StRewriterReplaceWithPanelPresenter` | remove; two `SpCodePresenter`s in the rule pane are enough |
| Cheat sheet + "More help" | `StRewriterCheatSheetPresenter` | removed → status-bar hint and a toolbar Help button |
| Help window | `StRewriterHelpBrowserPresenter` | kept, opened by Help |
| Rule loader window | `StRewriterRuleLoaderPresenter` | removed |
| Rule table + filter | `StRewriterRulesTableSelectorPresenter` | **reused** as the Load rule popover content |
| Scope dialog | `StRewriterScopeSelectorPresenter` | **reused** (phase 3 replaces it) |
| Occurrences window | `StRewriterOccurrencesBrowserPresenter` | its content becomes the **Occurrences** tab |
| Commands | `StRewriter*Command` (`StCommand` subclasses) | rewritten as the toolbar commands |
| Rule data | `StRewriterRuleHolder` (Backend) | **reused** as the shared rule model |
| Engines | `StRewriterPatternMatcher`, `StRewriterRBApplier`, `StRewriterRenrakuApplier` (Backend) | unchanged |

Today the windows share no model: each `Open…` command copies `lhs`/`rhs` text into a new window. The redesign removes that.

## Structure

```
StRewriterPresenter (StPresenter)          ← new, window "Rewriter", 1000@600
├── toolbar          SpToolbarPresenter     (commands, like the Playground)
├── rulePane         StRewriterRulePanePresenter   (new)
│   ├── expressionRadio / methodRadio       SpRadioButtonPresenter
│   ├── searchForEditor, replaceWithEditor  SpCodePresenter (pattern mode)
│   └── error label                         SpLabelPresenter, hidden when valid
├── resultsNotebook  SpNotebookPresenter
│   ├── Match        StRewriterMatchPresenter        (from the Match Tool)
│   ├── Occurrences  StRewriterOccurrencesPresenter  (from the Occurrences window)
│   └── Changes      StRewriterChangesPresenter      (action bar + StChangesBrowserPresenter)
└── statusbar        cheat-sheet hint
```

Layout: `SpBoxLayout newTopToBottom` with toolbar (`expand: false`), then `SpPanedLayout newLeftToRight positionOfSlider: 40 percent` (rule pane | notebook), then status bar (`expand: false`). The rule pane is itself a `SpPanedLayout newTopToBottom` (Search for / Replace with).

### The shared rule

Use **one `StRewriterRuleHolder`** owned by `StRewriterPresenter`. It already has `lhs`, `rhs`, `isRuleForMethod`, `pharoCode` and `name`. The rule pane writes into it (`whenTextChangedDo:` on both editors, `whenActivatedDo:` on the radios). The tabs read it when an action runs. Keep it a plain object: nothing needs to observe it except the validation (next section), which the rule pane runs itself.

Loading a rule (popover) sets the editors' text and the radio buttons. The holder then updates through the same events.

### Live validation (Expression / Method)

The current code parses with `OCPatternParser parseExpression:` / `parseMethod:` (see `StRewriterPatternMatcher class>>parsePatternAST:isForMethod:`). For validation, **don't** use the `…onError:` variants: `OCProgramNode>>checkFaulty:` calls your block and then *still signals* the error unless the block returns non-locally. Use the faulty parse instead, which never signals (class side, inherited from `OCParser`):

```smalltalk
ast := OCPatternParser parseFaultyExpression: aString.   "or parseFaultyMethod:"
ast isFaulty ifTrue: [
	| notice |
	notice := ast allErrorNotices first.
	notice messageText. notice position ]
```

On every text change of either editor:

1. Parse in the selected mode. If it succeeds: hide the error, enable Match/Find/Transform.
2. If it fails: show the message, underline the error, disable the three actions. Then try the **other** mode; if that parses, show "This parses as a method pattern — [Switch to Method]". Never switch by itself.

The **underline** uses `SpTextPresenterDecorator` (package NewTools-SpTextPresenterDecorators). Create it with `interval:`, `underline: true` and `underlineColor:`, then call `codePresenter addTextSegmentDecoration:` / `removeAllTextSegmentDecorations`.

Enabling and disabling toolbar buttons: commands answer `canBeExecuted`, and the toolbar has to be refreshed after a change. Look at how the Playground or Inspector updates its toolbar; if nothing fits, rebuild it with `toolbar fillWith:`.

Pattern editors: today they call `withoutSyntaxHighlight`. Use `beForScripting` (or the default) so highlighting is on. Pattern syntax (backticks) may style oddly; check that it is readable.

### Toolbar (Playground style)

The model to copy is `StPlaygroundPagePresenter`:

```smalltalk
initializeToolbar
	toolbar := self newToolbar
		displayMode: self application toolbarDisplayMode;
		addStyle: 'stToolbar';
		fillWith: self toolbarActions;
		yourself

toolbarActions
	^ CmCommandGroup forSpec
		in: [ :group | self class toolbarCommands do: [ :each |
			group register: (each forSpecContext: self) ] ];
		yourself
```

`toolbarCommands` answers the command classes sorted by `#order`. Each command is a `StCommand` subclass with class-side `defaultName`, `defaultDescription`, `defaultIconName`, `order` and `defaultShortcut`; `StCommand>>asSpecCommand` turns `defaultShortcut` into the Spec command's `shortcutKey:`. Look at `StPlaygroundDoItCommand`, which is small.

Commands:

| Order | Command | Shortcut | Does |
|---|---|---|---|
| 10 | Match | Cmd+Enter | `matchTab performMatching`, select Match page |
| 20 | Find | Cmd+F ⚠ | compute occurrences in scope, select Occurrences page |
| 30 | Transform | Cmd+T | compute changes in scope, select Changes page |
| 40 | Scope ▾ | – | menu button (below) |
| 50 | Load rule ▾ | – | popover button (below) |
| 60 | Help | – | open `StRewriterHelpBrowserPresenter` |

⚠ **Shortcuts:** `SpPresenter>>bindKeyCombination:toAction:` is commented as deprecated in favor of actions. Register the same command group as **actions** on `StRewriterPresenter` (`self addActionGroup:` / `actions:`, from `SpTActionContainer`) so the shortcuts work anywhere in the window. **Cmd+F is the text editor's own find**, and the editor has focus most of the time, so it will probably win. Test it; if it does, use something else (e.g. Shift+Cmd+F). Check Cmd+T in the code editor too.

**Scope (menu button).** It isn't a plain command, so add it as an item: `toolbar addItem: (self newToolbarMenuButton …)`. `SpToolbarMenuButtonPresenter>>menu:` is deprecated (2026-03-26) → use `actions:` with an `SpActionGroup`. Items:

- **Whole image**: scope = nil, meaning all classes.
- **Packages & classes…**: opens the Rewriter's `StRewriterScopeSelectorPresenter` with `openDialog`, and in `okAction:` stores `selectedClasses`.

Keep one scope-selector instance in `StRewriterPresenter` so the selection persists between uses. After a change, set the button's `label:` to "Scope: Whole image" or "Scope: 2 packages, 14 classes" (`SpToolbarButtonPresenter` has `label:` / `whenLabelChangedDo:`).

**Load rule (popover button).** `self newToolbarPopoverButton label: …; icon: …; content: [ … ]`. The content block answers a new `StRewriterRulesTableSelectorPresenter`. The Morphic adapter (`SpMorphicToolbarPopoverButtonAdapter>>execute`) builds a `SpPopoverPresenter` and pops it up. `ScopesPresenter>>toolbarButtons` uses the same widget; it is a working example.

- The table selector has no selection event in its API; add one, e.g. `whenRuleChosenDo:` on activation, forwarding `rulesTable whenActivatedDo:`.
- On activation, load the rule into the rule pane and close the popover with `SpPopoverPresenter>>dismiss`. The popover is created inside the adapter, so the content has to reach it, probably through `owner`. **Test this first.**

### Match tab

Move `StRewriterMatchToolPresenter`'s inside here, without its own rule editor or checkbox (they come from the shared rule):

- top: test-code `SpCodePresenter` (`beForScripting`, today seeded with `StRewriterDemoRules defaultRule pharoCode`)
- middle: matches list | bindings table (keep `performMatching`, `selectedMatchChanged:`, `getBindingsItemsForMatch:`; selecting a match does `codeEditor selectionInterval: match key sourceInterval`)
- bottom: **rewritten preview** (new). Build an `RBParseTreeRewriter` from the rule the same way as `StRewriterRBApplier class>>rewriter:` (`replace:with:` or `replaceMethod:with:`), run it on the parsed test code (`executeTree:`), and show `tree formattedCode`. If the rule has no rhs, hide it.

`StRewriterMatchToolPresenterTest` already covers matching and bindings; move it over.

### Occurrences tab

The engine stays `StRewriterRenrakuApplier`:

- whole image: `obtainCritiquesOfAllMethodsForRules: { ruleHolder }`
- scope: `obtainCritiquesOf: methods forRules: { ruleHolder }`, where methods = selected classes' `methods , class methods` (see `StRewriterExpressionFinderPresenter>>searchExpressionOnAllClasses`)

Each critique has `sourceAnchor entity` (the `CompiledMethod`) and `sourceAnchor interval`.

UI: `SpTreeTablePresenter` with roots = packages, children = classes, then methods. Group the critiques yourself: method → `methodClass` → `package`. Add a count column. Next to it, a read-only `SpCodePresenter` with `beForMethod:`, `text:` and `selectionInterval:`; the old `StRewriterOccurrencesBrowserPresenter>>connectPresenters` does exactly this. Double-click: `method browse`. Above it, a label: "14 occurrences in 11 methods · scope: …".

### Changes tab (phase 1: embed only)

The engine stays `StRewriterAbstractApplier defaultEngineApplier` (= `StRewriterRBApplier`):

- whole image: `calculateAllChangesForRules:`
- scope: `calculateChangesForClasses:transformationRules:`

It answers the `RBTransformationRule changes` collection.

**Embedding `StChangesBrowserPresenter`.** It is an `SpPresenterWithModel`, so `self instantiate: StChangesBrowserPresenter on: changes` works (or `changesBrowser model: changes` on a kept instance). Its `open` is overridden to `openDialog`, and the dialog's OK runs `accept`; when you embed it, neither happens. It is in Refactoring-UI, so keep phase-1 changes to it minimal and additive:

- add `selectAll` / `selectNone`. `selectedItems` is private; after changing it, refresh the tree's checkbox column.
- add `pickedChangesCount`, or expose `pickedChanges` (it already exists).
- apply from outside: call its `accept` (it calls `okToChange`, then `ReChangeManager instance performChanges: self pickedChanges` inside a job).

`StRewriterChangesPresenter` puts above it:

- a label "N changes in M methods"
- **Select all** and **none**: two `SpLinkPresenter`s with `label:` and `action: [ … ]`. `action:` takes any block, not only a URL.
- an **Apply selected (k)** `SpButtonPresenter`

After applying, show "Applied k changes" with an **Undo** button that calls `ReChangeManager instance undoLastRefactoring` (it undoes the last composite, as a job).

**Known issue to leave for phase 2.** `pickedChanges` only selects **roots** (`changesTree roots select: [ :i | selectedItems includes: i ]`), so unchecking a child does nothing. For Rewriter changes the roots are probably the per-method changes themselves, so it may not show up in phase 1. Check what `changesToDisplayIn:` answers for a Rewriter transform before you decide.

**Remove the "1–2 minutes" confirm** in `StRewriterApplyRuleOnAllClassesCommand>>execute`: Transform only computes a preview. Replace it with progress and a **Cancel** button in the status bar, as in the mockup's "Transform running" state. This needs the computation in a background process:

- The engines currently report progress through `displayingProgress:` / jobs (Pharo's world progress bar). Route that into the status bar instead.
- Bring results back to the UI thread, and stop the process when the user presses Cancel or closes the window.
- Disable Match/Find/Transform while it runs.
- Find can take a while on the whole image too, so it should use the same mechanism.

### Window, menu, status bar

- `windowTitle` → `'Rewriter'`; `defaultPreferredExtent` → `1000 @ 600`; `initializeWindow:` sets `aboutText:`.
- One world-menu entry: class-side `menuCommandOn:` with `<worldMenu>`, item 'Rewriter', `parent: #Browsing`. Remove the `menuCommandOn:` of the three old presenters.
- Status bar: the Playground uses a plain presenter (`StPlaygroundPagePresenter>>initializeStatusbar`). Put a label with "`x var · `@x list · ``x recurse · `.x statement · `#x literal". The old cheat sheet listed "`" twice; "recurse into" is "``".
- Empty states: each tab starts with a label ("Press Find (…) to search the scope"). Swap it for the content on first result, e.g. with a `SpBoxLayout` you `removeAll` / `add:`, or by keeping two presenters and changing the layout.
- Tab counts: notebook page titles ("Occurrences (14)"). Check whether `SpNotebookPage>>title:` updates live; if not, rebuild the page.

### Tests

- `StRewriterAbstractToolTest` checks class-side `descriptionText`, `icon` and `iconName`; make `StRewriterPresenter` pass it.
- Move the Match Tool tests to the Match tab presenter.
- New tests:
  - Validation: a method pattern in Expression mode disables actions and offers the switch; switching enables them.
  - Load rule: fills both editors and the mode.
  - Find on a small class scope fills the Occurrences tree.
  - Transform on a small scope fills the Changes tab, without applying anything.
- Presenters can be tested without opening (`StRewriterPresenter new`). Simulate clicks with `click` / `clickAtIndex:`, as the existing tests do. Tests that open windows must close them in `tearDown`.

### Small bugs to fix on the way

- The cheat-sheet text lists "`" twice (fixed by the status-bar hint).
- `StRewriterExpressionFinderPresenter`: `searchButton` / `searchOnAllClassesButton` have each other's names (it goes away anyway).
- Class comments of the old presenters mention Save/Open Applier, which don't exist.

## Phase 2 — Changes browser redesign

All in `StChangesBrowserPresenter` (Refactoring-UI), so Iceberg (`IceTipCritiquesBeforeCommitBrowser>>doAutofix`) benefits too:

- Make it a first-class embeddable presenter. Today `open` is overridden to `openDialog`. Keep the dialog mode for current users, but move the Select all / none / Apply bar into it so the Rewriter's wrapper becomes thin.
- **Cascade**: checking a class checks its methods; Apply uses the checked **leaves** (fix `pickedChanges`).
- Group by class if the roots are flat method changes.
- Layout left-to-right: tree | diff. The diff should follow the **selection** (`whenSelectionChangedDo:`), not activation (`whenActivatedDo:` + `activateOnSingleClick` misses the keyboard). `SpDiffPresenter` has `showBoth` / `showOptions:`; check whether it can be side by side.
- After Apply: "Applied k changes · Undo".
- Tri-state parent checkbox is an Ideal item: it needs Spec work.

## Phase 3 — Scope selector

`ScopesManager singleInstance` holds named scopes shared by refactorings (`StRefactoringPreviewPresenter` shows them in a drop list; the Scopes Editor is `ScopesPresenter`, world menu → Refactoring). Improve those presenters, then replace `StRewriterScopeSelectorPresenter`. The Rewriter's Scope menu then lists Whole image, the named scopes, "New scope from packages/classes…" and "Edit scopes…".

## Spec improvements for the Ideal view

- **Segmented control** (exclusive toggle group) for Expression | Method. No such presenter in Spec2 today.
- **Tri-state checkbox**, also as a tree-table checkbox column, for partly checked classes.
- **Primary/accent button style** for "Apply selected", if the theme has none.
