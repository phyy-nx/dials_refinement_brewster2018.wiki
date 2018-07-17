In the paper, Figure 7 shows the results of using time-dependent ensemble refinement, or, batching the data into groups of ~3.0-4.5K images and performing joint refinement on each batch, then re-integrating using the new crystal models.  This accounts for small variations in sample position relative to the detector.  We have provided a script (cctbx.xfel.stripe_experiment) to set this up.

```
cd $scratch; mkdir batched; cd batched
for i in `seq 11 22`; do mkdir r00${i}; cd r00${i}; cctbx.xfel.stripe_experiment mp.queue=psanaq mp.nproc=12 striping.results_dir=${scratch}/results striping.trial=${trial} striping.run=$i ../stripe.phil striping.chunk_size=3000 striping.stripe=False; cd ..; done
for i in `seq 26 29`; do mkdir r00${i}; cd r00${i}; cctbx.xfel.stripe_experiment mp.queue=psanaq mp.nproc=12 striping.results_dir=${scratch}/results striping.trial=${trial} striping.run=$i ../stripe.phil striping.chunk_size=3000 striping.stripe=False; cd ..; done
```
Where ${trial} is the [batch integration](Integration-in-batch) trial and stripe.phil contains these parameters:

```
combine_experiments.clustering.use=False
combine_experiments.output.min_reflections_per_experiment=10
reintegration.integration.lookup.mask=/reg/data/ana14/cxi/cxi78513/res/brewster/paper_2017/masks/mask.pickle
refinement.refinement.parameterisation.detector.fix_list=Tau1,Tau2,Tau3
refinement.refinement.parameterisation.auto_reduction.min_nref_per_parameter=1
```
