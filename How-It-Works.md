 # Contents
1. [Overview](#overview)
2. [Network Types](#network-types)
3. [Network Alignment](#network-alignment)
4. [Network Rotation](#network-rotation)
5. [Network Volume Fraction](#network-volume-fraction)

# Overview
This code creates computational fiber networks of varying type, size, alignment, and density (volume fraction) in Matlab. 

Networks are generated from either Voronoi tessellations or Delauanay triangulations of point clouds, as shown below: 

![](https://user-images.githubusercontent.com/26487423/139488625-a2cd2d8c-243d-4a73-ac6f-084900d8ce53.png)

The seed points for network generation thus become one of the main ways to control network architectural features. Currently, seed points are generated quasi-randomly using Matlab's rand() function to create n number of points in 3D. The number of seed points for a specific network will depend on the network type, size, alignment, and volume fraction/fiber density. Calculation of the number of seed points is discussed further below. 

# Network Types
Currently, this code supports two different types of networks: 1) Voronoi and 2) Delaunay networks. 

Voronoi networks are generated from the seed point cloud using Matlab's built-in voronoin() function (voronoin, rather than voronoi, is used to create the tessellation in 3D). 

Delaunay networks are generated from the seed point cloud using Matlab's built-in delaunay() function. 

# Network Alignment


# Network Rotation

# Network Volume Fraction
![f1]

# Seed Point Generation and its Relationship to Network Architecture

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\Phi=\frac{lA_f}{x^2}