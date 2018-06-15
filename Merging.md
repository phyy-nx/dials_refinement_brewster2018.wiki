We use cxi.merge for merging the batch refined data.  First, set up the merging folder and merging script, merge.sh.  This script uses the best practices shown in Table 9.

```
cd $scratch; mkdir merging; cd merging
```

merge.sh:

```
#!/bin/csh -f
# From Kern et al (2014), adapted with latest features like include negatives and postrefinement

set trial = $1

set runs1 = 11,12,13,14,15,16,17,18,19,20,21,22
set runs2 = 26,27,28,29
set datastring1 = `python -c "print ' '.join(['data=${scratch}/batched/r%04d/combine_experiments_t${trial}/final_extracted'%i for i in [${runs1}]])"`
set datastring2 = `python -c "print ' '.join(['data=${scratch}/batched/r%04d/combine_experiments_t${trial}/final_extracted'%i for i in [${runs2}]])"`

set tag = batched_thermo18_${trial}
echo $tag

set effective_params = "d_min=1.8 \
output.n_bins=10 \
${datastring1} \
${datastring2} \
model=4OW3.pdb \
backend=FS \
nproc=24 \
merge_anomalous=False \
plot_single_index_histograms=False \
scaling.algorithm=mark0 \
raw_data.sdfac_refine=True \
raw_data.error_models.sdfac_refine.random_seed=42 \
raw_data.error_models.sdfac_refine.minimizer=simplex \
scaling.mtz_file=4ow3-sf.mtz \
scaling.mtz_column_F=iobs \
include_negatives=True \
scaling.show_plots=False \
scaling.log_cutoff=7. \
scaling.report_ML=True \
postrefinement.enable=True \
set_average_unit_cell=True \
rescale_with_average_cell=False \
significance_filter.sigma=0.5 \
output.prefix=anom_${tag}"

set eff_params2 = `echo $effective_params|sed -e "s/anomalous=False/anomalous=True/g"|sed -e "s/anom_/noanom_/g"`
set eff_params3 = `echo $eff_params2|sed -e "s/1.8/1.572445/g"|sed -e "s/bins=10/bins=15/g"|sed -e "s/thermo18/thermo16/g"`

cxi.merge ${effective_params}
cxi.xmerge ${effective_params}

cxi.merge ${eff_params2}
cxi.xmerge ${eff_params2}

cxi.merge ${eff_params3}
cxi.xmerge ${eff_params3}
```

You will need 4OW3.pdb and 4ow3-sf.mtz which can be conveniently retrieved using phenix.mtz.dump 4OW3 --mtz.  Put the merging job on the cluster thusly:

```
bsub -n 12 -q psanaq -o batched_thermo18_${trial}.out ./merge.sh ${trial}
```
where ${trial} is the trial number used in [batch integration](Integration-in-batch).