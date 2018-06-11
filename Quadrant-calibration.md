Use the program, cspad.quadrants_cbf, as shown the the Jupyter notebook for figure 2.  First, create the composite maximum:

```
cd $scratch/averages/ds1
cxi.image_average_cbf *max*r001[3-9].cbf *max*r002[0-2].cbf -v -m maxmax_rg1_r13-22.cbf
```
Then run the alignment program 
```
cspad.quadrants_cbf maxmax_rg1_r13-22.cbf plot_range=-0.05,0.42 -p multi_angle=True
```

Note, cxi.image_average_cbf is customized for cspad cbf files.  The general-purpose image averaging program is dxtbx.image_average.

Now, deploy the new metrology
```
cxi.cbfheader2slaccalib cbf_header=maxmax_rg1_r13-22_cc.cbf out_metrology_file=cxi78513_rg1_r13-22_Ds1_v1_0-end.data.aaron
cp cxi78513_rg1_r13-22_Ds1_v1_0-end.data.aaron $calib/geometry
cd $calib/geometry
ln -fns cxi78513_rg1_r13-22_Ds1_v1_0-end.data.aaron 0-end.data
```


