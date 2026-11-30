# Lab interface and control guide

## Button strategy

| Role | Appearance | Behavior |
| --- | --- | --- |
| Step / Visit next / Next | Filled dark blue | Advance the current lesson by one explained action. Only available when that action is possible. |
| Begin add/remove/search; Start traversal | Blue outline | Prepare an operation. Begin does not mutate the data; Step performs its first action. |
| Play / Pause | Blue outline; tinted while playing | Continue the current operation automatically, or pause after its current action. No restart or data regeneration. |
| Replay current run / Replay merges / Replay packing | Neutral outline | Return to the start using the applied data. Unapplied edits do not create a new dataset. |
| New deck / Generate random… / Load example | Neutral outline | Create a new example. Deliberately distinct from Reset. |
| Clear heap / Clear tree | Red outline | Remove all data from the current sandbox. |
| Topic, mode, and implementation choices | Neutral or blue outline; blue tint and underline when selected | Change the view or mode. Selected state is also exposed through `aria-pressed`. |
| Zoom / Fit | Compact outlined controls within the diagram panel | Change the view without changing the data or algorithm. |

Primary actions share the same dark blue, typography, border radius, and 44-pixel minimum height. Diagram view controls use a 36-pixel minimum. All interactive controls have a visible keyboard focus ring. Green and red communicate success or error together with text, rather than serving as primary action colors.

## Interaction contract

- Controls follow the order **Set up → Choose an operation → Step through** where a lab has separate operations. Simpler algorithm lessons place settings before **Step → Play → Reset**.
- Step advances one meaningful action. The granularity is stated in the page: a comparison or swap in sorting, one key insertion in hashing, one item placement in packing, one merge in Huffman, and one comparison or link change in a BST.
- While Play is running, manual stepping is disabled and the button becomes Pause. At completion, both Step and Play are disabled. The visible playback state explains whether the lesson is ready, playing, completing an animation, or finished.
- A paused asynchronous sorting action finishes safely. Reset and setup changes are temporarily unavailable during that action so an old animation cannot modify a newly reset deck.
- Apply and Load actions start a fresh run or replace data as labeled. An example picker alone does not replace the current dataset. Shared lesson forms block playback while edited inputs wait for Apply. Current-run algorithm/source changes may restart the same data when the surrounding group says so. Clear or generation may replace a pending sandbox operation. Begin buttons are unavailable during a pending heap/BST operation.
- Invalid input receives visible feedback and disables progression. Huffman never silently substitutes its default dataset, and hashing never silently drops or truncates malformed keys.
- Playback speed moves from slow on the left to fast on the right. Reset does not change it.
- Results and errors use an appropriate live status region. The card workbench supports Enter/Space selection as well as mouse and drag interactions.
- The shared Browse labs menu closes with Escape or an outside click. Hub navigation and all bundle assets remain relative paths.

## Intentional differences

The ADT Explorer is a direct-operation sandbox, the card workbench is a manual practice tool, and the paradigm page is a conceptual lesson. They do not acquire artificial Play buttons. Their operations still use the same button roles, selection treatment, status feedback, and navigation.

Diagrams retain the visual encodings their topics need. A heap comparison, a shortest-path relaxation, and a packed item should not be forced into one diagram format. Consistency comes from the surrounding controls and from explaining each visual state.

## Maintaining the system

`lab-ui.css` owns shared control presentation. `lab-ui.js` receives playback state explicitly from each algorithm controller and reflects selected modes for accessibility. Mark controls with `data-ui-role` instead of introducing new meanings for blue buttons. Keep algorithm state and stepping in the individual demonstration; do not infer it from button text or DOM mutation.

## Additional lab interaction conventions

- The six active added pages share `explorer.css`; five share recorded-state playback through `FramePlayer` in `explorer.js`. Each HTML page supplies its own algorithm states.
- Back revisits the previous action; Reset replays the current example or operation. Changing setup replaces the example. Play has the same Pause/completion semantics as the existing labs.
- Graphs put the trace beside the drawing. AVL, recurrence, and maximum subarray put the trace immediately above their principal diagram. Wide matrices, arrays, node memory, and trees scroll inside their own panels.
- The bounds lab uses immediate parameter feedback instead of artificial playback. Finite sample checks and analytic asymptotic relationships are labeled separately.
