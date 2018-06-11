We will use the program cxi.mpi_submit to put the indexing and integration jobs on the cluster.  In practice, we use a cctbx.xfel gui to automatically manage job submission and process.  For more information on the gui, contact the authors.  Here, we show the command line version of processing.

```
cd $scratch
mkdir phils; cd phils
```

Create thermo_t000.phil, consisting of these lines:

```
input {
  address = "CxiDs1.0:Cspad.0"
}
format {
  cbf {
    detz_offset = 580.119
    invalid_pixel_mask = "/reg/data/ana14/cxi/cxi78513/res/brewster/paper_2017/masks/mask.pickle"
  }
}
dispatch.integrate=False
dispatch.dump_indexed=True
output.composite_output = False
border_mask {
  border=1
}
spotfinder {
  filter.min_spot_size=2
  threshold.xds.gain=25
  threshold.xds.global_threshold=100
}
indexing {
  known_symmetry {
    space_group = P6122
    unit_cell = 92.9 92.9 130.4 90 90 120
  }
  refinement_protocol.d_min_start=1.7
}
```