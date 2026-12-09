FungiGrowthJ — 0.3.68 Manual Seed: Filled Colony ROI
====================================================

PURPOSE
-------
Fix the local manual-seed result when the returned ROI follows the thickness
of the black marker stroke instead of representing the enclosed colony area.

CHANGE
------
After local dark-marker thresholding and conservative closing, FungiGrowthJ:
1. runs the standard Fill Holes operation;
2. explicitly fills background components enclosed by the marker inside the
   user-drawn polygon using a local flood-fill safeguard;
3. extracts the resulting filled colony candidate.

The manual polygon remains only a local detection window. It is NOT used as
the colony boundary.

NEIGHBORS
---------
Only the currently selected proposal ROI is replaced. Other proposed ROIs are
preserved unchanged. Any conflict between the recovered colony and a neighbor
is intentionally left for ROI Review / Cut-Trim.

MASK
----
The existing manual agar exclusion-mask workflow is preserved.

VERSION
-------
FGJ_SingleImage 0.3.68-manual-seed-filled-colony

VALIDATION
----------
JavaScript syntax checked with Node.js `node --check`.

TEST
----
Use the same difficult plate. Draw a loose polygon around the problematic
colony. The resulting proposed ROI should enclose the colony interior rather
than tracing only the marker band.
