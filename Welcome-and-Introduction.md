# 1. Introduction
## Workflow rather than tool
This tutorial covers a suite of geoprocessing tools designed to support a workflow for
simplifying an evaluation model feature class within the geodesign framework. The
initial motivation for this toolset was to reduce the file size of 10 evaluation model
shapefiles so that they could be run efficiently on Geodesignstudy.com during the
Geodesign Workshop held 6-8 May 2015 at the University of Washington – Seattle. The
tools and workflow described herein were designed to accomplish this in two ways: by
reducing both the feature and vertex counts of a feature class. While the toolset is
designed to support similar workshops in the future, it might also be used to simplify
any geodesign evaluation model regardless of purpose. The workflow and tools were
developed simultaneously and iteratively and so leave room for any alterations that
you see fit while using them. While this tutorial assumes the general workflow they
were intended to be used in, you are free to use the tools in whatever order you prefer
and to edit them as you see fit. This tutorial also includes sample data to demonstrate
the workflow. Data provided by permission of King County.
# Software Requirements
The evaluation simplification tools were developed in ESRI’s ArcGIS version 10.2.2 and
10.3, so they are intended to be used in ArcMap version 10.1 or later – the most recently
tested version was ArcGIS 10.3. A separate toolbox is provided for version 10.1/10.2 and
for version 10.3. An Advanced (ArcInfo) license was the only one available during
development, so it is unknown if other license levels are able to run the tools. The
Spatial Analyst extension is also required to use one of the tools, Raster Focal Mean.
# Support
While no formal support process is provided, please do not hesitate to contact John
Ritzman at jar29@uw.edu with any questions or comments pertaining to these tools.
