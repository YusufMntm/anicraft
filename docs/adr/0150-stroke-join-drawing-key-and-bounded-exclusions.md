# ADR 0150: Stroke joins: the drawing key, the selection overlay, and what stays unjoined

* Status: accepted (2027-01-01)
* Relates to: ADR 0031 (merge drawing), ADR 0046 (stroke joins), ADR 0073 (groups), ADR 0136
  (the third issue batch, which held #620 and named its conditions), ADR 0138 (fills that share
  an edge), user issue #589, pull request #620

## Context

ADR 0136 held #620 until the join was built once per evaluated frame, chained through the
shared linear builder, budgeted, and applied to the exports. That is now in `crates/doc`
(`stroke_join.rs`): one planner feeds the stage, SVG, Lottie, HTML export and Convert Lines to
Fills.

Review on Windows found three gaps and one open question:

1. The selection overlay (the stipple on a selected raw drawing) still outlined each raw piece
   on its own, so a selected corner showed two caps where the chosen Join should show.
2. A Join change while selected did not show until deselect, because the overlay never read
   the joined outline at all.
3. Blocker endpoints were gathered per layer scope. A line of another drawing on the same
   layer that ended on a corner capped it, and the open question from review asked that two
   drawings never join, whatever their endpoints.

## Decision

### The drawing key

A stroke joins only pieces of its own drawing. A drawing is a run of merged raw shapes in one
layer with nothing else between them: the evaluator sets `DisplayItem::joins` on every merged
shape that follows the one before it in its layer, and any other element ends the run. The
planner counts drawings along the display list (a new one starts wherever `joins` is false),
and the scope of every endpoint grid is the layer, clip, mask, fade group, space **and
drawing**.

Consequences:

* Each drawing gets its own endpoint grid, built from that drawing's pieces only (joinable or
  blocking). Another drawing's endpoint, even on the same layer at the same point, neither caps
  nor blocks a corner.
* Independent drawings never join: a run has to be one drawing, and its grid never sees another.
* A junction of three pieces of the same drawing still stays unjoined (exclusion A below).
* An object between raw pieces splits the drawing. Pieces above an object in the layer, including
  older imported raw pieces, start a new drawing when an object sits between them and the pieces
  below it, so a corner across that object does not join.
* Element-level joins (Convert Lines to Fills) already take one slice of elements as one scope and
  are unchanged.

### The selection overlay uses the frame's joins

For each frame, the stage builds `SelectionJoins` from the display list's `stroke_joins`:

* A join whose pieces are **all** selected draws its joined outline once, at its first piece,
  with that piece's transform and stroke. The other pieces are skipped, since the joined outline
  covers them. The outline is the same one the stage draws, so corners show the chosen Join.
  The covered pieces also hide nothing in the occluder pass: a later piece of the same selected
  corner must not remove the stipple from the joined outline. Unselected artwork above the corner
  still hides what it covers.
* A join with an unselected piece keeps each selected piece's own outline. Nothing unselected is
  stippled. This is a known gap (exclusion E below).
* Joins that are not opaque solid uniform strokes have no record and keep their caps, exactly as
  on the stage.

The map is built in one pass over the joins (linear in the pieces they cover) and rebuilt every
frame. There is no outline cache, so nothing can go stale: a Join change is a command that
changes the session's state, the display list is cached per state, frame and scene, and
undo/redo is the same. The overlay therefore follows a Join change or undo at once, and switching
frame or scene shows that frame's joins.

### Exports and headless evaluation

Stage, selection overlay, SVG, HTML, Lottie, PNG and Convert Lines to Fills all read the same
`stroke_joins`, so they agree on which corners join. The headless CLI and MCP evaluate the same
display list, so their results change only in the selection overlay, which they do not draw,
and in the drawing key (a corner that another drawing capped before now joins, in every export).

## Bounded exclusions

These stay as they are. Each is a known limit, not a failure, and none is fixed here.

A. **Three-way junctions of one drawing stay unjoined.** A corner where a third piece of the
   same drawing meets the corner's endpoint has no well-defined join, so each piece keeps its
   cap. Test: `raw_stroke_join_skips_semi_transparent_and_three_way_corners`.

B. **Translucent strokes stay unjoined.** Overlapping translucent strokes composite (their darkness
   builds up where they meet), and a joined outline would fill a corner once and lose that
   buildup. Non-opaque runs still block corners of the opaque drawing around them. Test:
   the same semi-transparent case.

C. **Budget.** Joins are capped at `MAX_JOIN_EDGES` (50,000) edges per evaluated frame; past it,
   the remaining runs keep their caps. Grids read at most `MAX_GRID_STEPS_PER_EDGE` path commands
   per edge, and a drawing whose grid does not fit gets none (a partial grid could miss a
   junction's third end). Chaining is linear: the 10,000-edge test asserts its counted work stays
   within a constant multiple of the edges. Tests: `raw_stroke_join_chains_ten_thousand_edges_in_linear_work`,
   `raw_stroke_join_stops_past_edge_cap`, `raw_stroke_join_leaves_a_corner_unjoined_when_its_blockers_are_too_big_to_index`.

D. **Once per evaluated frame.** The join is planned once when the frame is evaluated and
   recorded on the display list. Renderers, exporters and the overlay read that record; none of
   them re-plans. A frame is re-planned only when the document, frame or scene changes.

E. **Partial selection keeps caps (selection overlay).** Selecting some pieces of a drawing
   shows each selected piece's own outline, so its corner keeps caps on the overlay. Showing the
   joined corner for a partial selection would need the overlay to clip the joined outline to
   the selected pieces; that is a follow-up, not part of this decision.

## Consequences

* The overlay reads `stroke_joins`, so it is the one place that has to follow the planner's
  rules. Its tests (`join_selection_tests` in `src/stage.rs`) check relations on the outline
  (covered, not covered), not exact coordinates.
* Drawings separated by any other element no longer block each other's corners. A corner drawn
  next to another drawing's endpoint now joins where it used to show caps.
* Follow-ups, separate from this ADR: the partial-selection overlay (E), and three-way and
  translucent corners as a design of their own (A, B).
