We will use the program cxi.mpi_submit to put the indexing and integration jobs on the cluster.  In practice, we use a _cctbx.xfel_ gui to automatically manage job submission and process.  For more information on the gui, contact the authors.  Here, we show the command line version of processing.

```
cd $scratch
mkdir phils; cd phils
```

Create thermolysin_t000.phil, consisting of these lines:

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
dispatch.integrate=False
dispatch.dump_indexed=True
output.composite_output = False
border_mask {
  border=1
}
spotfinder {
  filter.min_spot_size=2
  threshold.dispersion.gain=25
  threshold.dispersion.global_threshold=100
}
indexing {
  known_symmetry {
    space_group = P6122
    unit_cell = 92.9 92.9 130.4 90 90 120
  }
  refinement_protocol.d_min_start=1.7
}
```
Then put all of the indexing and integration jobs on the cluster

```
for i in `seq 11 22` `seq 26 29`; do cxi.mpi_submit input.experiment=cxi78513 input.run_num=$i mp.nproc=48 mp.queue=psanaq output.output_dir=results input.target=phils/thermolysin_t000.phil; done
```

