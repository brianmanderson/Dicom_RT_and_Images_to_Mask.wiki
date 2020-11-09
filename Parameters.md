## Parameter List
### Below is a list of the parameters, along with a brief description, which can be input into the DicomReaderWriter
1)	get_images_mask: Default (True) allows the user to read both DICOM image and RT structure files; it can be beneficial to set this argument to False when you only want to see what ROIs are present in the structure file;

2)	require_all_contours: Default (True) is set to True if the user requires that all contours be present to create the image and arrays;

3)	arg_max: Default (True) takes the arg_max of the mask created from the ROI contours. (Note: Using this argument can cause problems if structures overlap. For example, when pulling out liver and liver-disease contours, if you place the contour names in this order, [‘Liver’, ‘Disease’], with arg_max set at True, it will result in ‘Liver’ overriding ‘Disease’. In this case, writing [‘Disease’, ‘Liver’] is better, as this will make ‘Liver’ be equal to 2 and ‘Disease’ equal to 1.);

4)	Contour_Names: Default (None) provides a list of contour names, such as [‘Liver’], for the ROIs you would like to read from RT structures present within the images. (Please see note after ‘arg_max’ above regarding the order of contour names if ‘arg_max’ is set to True.);

5)	associations: Default (Empty Dictionary) allows for the creation of a dictionary to account for variations in ROI names ({variant_name: true_name}). For example, {‘Liver_BMA’: ‘Liver’} means that an ROI called ‘Liver_BMA’ should be treated as if it is called ‘Liver’.

6)	rewrite_RT_file: Default (False) rewrites the RT file that is present within the DICOM directory (when set to True);

7)	delete_previous_rois: Default (True) saves memory by deleting the previous ROIs when writing a new RT structure;

8)	template_dir: Default (None) allows the user to specify an RT template other than the one provided;

9)	create_new_RT: Default (True) saves memory by creating  a new RT with only predicted structures; when set to False, predictions will be added to 
the existing RT structure;

10)	desc: Default (‘’), short for ‘description’, anonymizes new .nii arrays as ‘Overall_Data_Description_X.nii.gz’ and 
‘Overall_mask_Description_yX.nii.gz’, where X is an index iterated from 0 upwards;

11)	iteration: Default (0) sets the iteration number as part of the anonymization process;

12)	get_dose_output: Default (False) is a Boolean that collects dose information from dose structures; and

13)	flip_axes: Default (False, False, False), a Tuple of size 3, allows the user to flip axes manually if data have been corrupted in the creation of 
the DICOM files.
