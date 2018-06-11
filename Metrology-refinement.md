After initial indexing we can refine the detector metrology.

```
cd $scratch
mkdir metrology; cd metrology; mkdir t000_refine; cd t000_refine
cspad.cbf_metrology $scratch/results/r001*/000/out $scratch/results/r002[0-2]/000/out flat_refinement=True method=expanding n_subset=3000 n_subset_method=n_refl n_refl_panel_list=10,26,42,58 | tee out.log
```
This will take quite some time.  It reads all of the indexed data and finds the images with the most reflections on the corners so the best metrology can be found.  Alternatively, the user can use a single run, or pick random images by leaving out n_subset_method and n_refl_panel_list.

Cycles of re-indexing and metrology refinement can be done in two ways.  A) Re-index the data from scratch using the new metrology, then re-refine the detector.  B) Just re-index the same set of images used in the previous cycle.  Option B was used for Brewster 2018, but both options are described here.

### Option A: re-index from scratch

After the first round of metrology refinement, a 0-end.data.cspad is produced.  Deploy this file to $calib/geometry as before (using a soft link), then re-index the data as done in [initial indexing](Initial-indexing).  Then, re-refine the metrology using the above command.  Repeat re-indexing and re-refinement until [convergence](Metrology-evaluation).

