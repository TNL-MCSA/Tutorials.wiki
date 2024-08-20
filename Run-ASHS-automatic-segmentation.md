ASHS (automatically segmented hippocampal subfields) 

Commands

      export ASHS_ROOT=/home/etienne/Desktop/ashs-fastashs_beta

      nohup bash -c 'for i in NI93*.nii ; 
      do $ASHS_ROOT/bin/ashs_main.sh -P -I ${i:0:14} -a ashsT1_atlas_upennpmc_wm_07172023 -g $i -f $i -w HPC_seg/${i:0:14} ;
      done' > outputBroca.log &