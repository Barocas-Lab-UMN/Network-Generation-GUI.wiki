# Contents
1. [System Requirements](#system-requirements)
2. [Running the GUI App](#running-the-GUI-app)
3. [GUI Options](#GUI-options)
4. [What if I don't want to use a GUI?](#what-if-i-dont-want-to-use-a-gui)

# System Requirements
All network generation codes are written in Matlab. Ensure that Matlab is installed on your machine, and that all files in the repository are downloaded before proceeding.

# Running the GUI App
To run the network generation gui, make sure the network generation files are on your Matlab working path. Then, simply double-click on make_nets_GUI.mlapp, or type make_nets_GUI into the Matlab command window. The following GUI should appear:
<img src="https://user-images.githubusercontent.com/26487423/78957840-109e6100-7aac-11ea-9dee-af4452bea660.PNG" width="700">

For more information on the GUI options, consult the section below. 

# GUI Options
## Basic Info Tab

### Network Type
<img src="https://user-images.githubusercontent.com/26487423/78325832-6fa92680-753e-11ea-9a38-4ddf62b501ca.gif" width="400">

The network type dropdown menu currently allows for two options: Delaunay and Voronoi networks. For more information on these types of networks, see the [How it Works](https://github.com/Barocas-Lab-UMN/Network-Generation-GUI/wiki/How-It-Works) page.

### Number of Networks
<img src="https://user-images.githubusercontent.com/26487423/78325833-6fa92680-753e-11ea-869b-729cce4ec930.gif" width="400">

Input the total number of networks that you would like to generate in this field. This must be an integer (what do you want half a network for?). If left blank, the default is 1 network. 
_**Note: This code does not currently support creating a range of network types, alignments, etc. at once. If you would like to make x number of networks with varying type/alignment/rotation/volume fractions, you must do so individually or through looping in an input script (not the GUI) at this time.**_

### Volume Fraction
<img src="https://user-images.githubusercontent.com/26487423/78325836-7041bd00-753e-11ea-8578-7fdee81e372a.gif" width="400">

Type the volume fraction **as a decimal** into this field. If left blank, the default value is 0.04. 

### RVE Side Length
<img src="https://user-images.githubusercontent.com/26487423/78325835-7041bd00-753e-11ea-875c-400aec604cd3.gif" width="400">

Input the dimension of your RVE into this field, in &mu;m. The default value if left blank is 20 &mu;m. _**Note: At this time, the code does not currently support non-cube shaped RVEs.**_ 

### Fiber Radius
<img src="https://user-images.githubusercontent.com/26487423/78571795-41507300-77ec-11ea-8b78-aff444560631.gif" width="400">

Type the fiber radius value you want for your networks in this field. Dimensions are in nm. The default value for this field if left blank is 100 nm. 

## Network Alignment Tab
<img src="https://user-images.githubusercontent.com/26487423/78957843-1136f780-7aac-11ea-9173-e68d0026a799.PNG" width="700">

### Direction of Alignment
<img src="https://user-images.githubusercontent.com/26487423/78579054-005d5c00-77f6-11ea-86f4-56589a78a324.gif" width="400">

### Network Alignment
<img src="https://user-images.githubusercontent.com/26487423/78579057-00f5f280-77f6-11ea-9517-7a73c2e0087b.gif" width="700">

## Network Rotation Tab

### Axis of Rotation
<img src="https://user-images.githubusercontent.com/26487423/78579052-005d5c00-77f6-11ea-8c4e-cea4d9bcd597.gif" width="400">

### Network Rotation
<img src="https://user-images.githubusercontent.com/26487423/78579051-ffc4c580-77f5-11ea-8ae2-1062fb436652.gif" width="700">

## Output Options Tab
<img src="https://user-images.githubusercontent.com/26487423/78957841-1136f780-7aac-11ea-850b-9572184a0be0.PNG" width="700">

### Save Directory
<img src="https://user-images.githubusercontent.com/26487423/78572289-e66b4b80-77ec-11ea-9dee-da0b4fcb4805.gif" width="700">

Choose where to save the generated network files. If left blank, network files will be saved in the working directory. If you would like the files saved elsewhere, press browse to navigate to and select the folder of your choice:  

### Network File Name


Choose which prefix you would like for the generated network files. This name will be appended with the network number. If you would like your networks to be named "my_network1", "my_network2", etc., type the string _my_network_ in the field. 

### Write File with Convert Value
Check this box if you would like a separate text file created with the convert value for your generated networks. If you are using these networks with the Barocas lab multiscale finite element code, you will need to know what the convert value is to dimensionalize the networks. 

### Network File Type
The network file type dropdown menu currently allows for two options: text files and .mat files. Generated networks can be saved as either file format. Only nodes and fibers variables are saved for .mat files; for more information on how the networks are saved the text file, consult [How it Works](https://github.com/Barocas-Lab-UMN/Network-Generation-GUI/wiki/How-It-Works).

### Save Network Images
Select this option if you would like to save Matlab .fig files of isometric views of your generated networks.

### Calculate Network Statistics when Finished
If you would like to analyze network statistics such as the fiber orientation, numbers of boundary and interior nodes, fiber connectivity, average fiber length, and network entropy, select this option to have these parameters calculated and written to a text file.

# What if I don't want to use a GUI?
Instead of using make_nets_GUI, simply call on the function create_volfract.m. You will need to pass values for the following variables (in this order):
* net_name (network file name- you choose the string) 
* net_type (network type- 'Delaunay' or 'Voronoi' only)
* num_nets (number of networks to make- integer)
* rve_len (RVE side length in &mu;m- double) 
* target_vol_fract (network volume fraction- double)
* align_dir (direction of alignment- 'X', 'Y', or 'Z' only)
* net_align (degree of network alignment- double value between 0.33 and 0.85 only) 
* net_rot (network rotation angle in degrees- double value between 0 and 90)
* rot_axis (axis of network rotation- 'X', 'Y', or 'Z' only) 
* save_path (save directory- string with full path)
* fiber_rad (fiber radius in nm- double)
* write_convert (flag for whether or not you want a text file with the convert value written; 1 for yes and empty brackets [] for no)
* save_image (flag for whether or not you want an isometric image of each network saved; 1 for yes and empty brackets [] for no)
* netfile_type (network file type for saving output; 'Text File' or .mat File' only)
* net_stats (flag for whether or not you want network statistics calculated after generation is done; 1 for yes and empty brackets [] for no)

All of these variables must be passed to the function or it will not work properly. For isotropic and/or unrotated cases, set net_align and net_rot to 0, and pass any axis (X, Y, Z) for align_dir and rot_axis, as these will not be used.