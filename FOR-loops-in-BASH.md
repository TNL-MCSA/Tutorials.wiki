Rationale

## Basic for loop structure

`for [VarName] in [criteria for the specific files you want] ; do [The command you want to be executed on all selected files] ; done`

You refer to your file in the command using $VarName
When creating a new file based on parts of the existing file name, you can use the file name using 
`${VarName:0:18} #using 18 characters starting from character 0`

Example: Display a series of images on Display (they will open 1 at a time, and the next one will automatically open when you close the previous one)

`for file in * ; do Display -gray -range 50 900 "${file:0:10}"*.mnc -label ../Template_labels_Left/"${file:0:10}"*.mnc ; done`

Example: obtain the mean SUVR within a mask 
File structure is [ID(7 character long)]/[ID+filetype]

`for file in * ; do mincstats -mask ../WM_0.99_new.mnc -mask_binvalue 1 "${file:0:7}"/"${file:0:7}"-FEOBV-*avg_suv_autoreg_ST.mnc -mean ; done`

The output will be a series of SUVR values based on the file's alphabetical order

## For loop with 2 variables

You can add variables in your for loop that is generated based on the text output of a command within the loop using something like 

`REF=$($echo [command you want the output of])`

The output must ONLY be what you're interested in. In Minc commands, this generally implies using -quiet
Echo means outputting the command's result as text

Example: Standardize a PET image based on the signal in a ROI

`for file in * ; do REF=$($echo mincstats -mask ../../refMask_fullCG_res.mnc -mask_binvalue 1 $file -mean -quiet) ; `
`mincmath -div -const $REF "${file:0:15}"*_ST.mnc "${file:0:18}"_SUVR_ST.mnc ; done`

Second example of ref region SUVR

`for i in FEOBV*.mnc ; do REF=$($echo mincstats -mask c2xSVBSS_er.mnc -mask_binvalue 1 $i -mean -quiet) ; `
`mincmath -div -const $REF $i s"${i:0:13}"_PrevST_SUVR.mnc ; done`