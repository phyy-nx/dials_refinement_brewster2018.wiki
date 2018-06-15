After metrology refinement, reprocess the data, using a new phil file:

```
input {
  address = "CxiDs1.0:Cspad.0"
}
format {
  cbf {
    detz_offset = 580.119
    invalid_pixel_mask = $scratch/masks/mask.pickle
  }
}
output.composite_output = False
spotfinder {
  filter.min_spot_size=2
  threshold.dispersion.gain=25
  threshold.dispersion.global_threshold=100
}
indexing {
  known_symmetry {
    space_group = P6122
    unit_cell = 93.28 93.28 130.81 90 90 120
  }
  refinement_protocol.d_min_start=1.7
  multiple_lattice_search {
    max_lattices = 2
  }
}

```

Changes: dispatch.integrate=False has been removed to enable integration, as has dispatch.dump_indexed=True, a parameter which dumps CBF files of the indexed images but here we want to save file space.  The indexing unit cell is updated to the refined unit cell after metrology refinement.  Finally, multiple_lattice_search.max_lattices=2 has been added to find second lattices during index.

Submit the job for processing as in [initial indexing](Initial-indexing).
