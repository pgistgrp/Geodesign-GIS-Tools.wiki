# Folder Contents
After downloading and unzipping the folder, you will find the following:

1. A folder named LayerFiles that contains Sys00_EvaluationTemplate.lyr, the
default 5-color (red-to-green) symbology for the evaluation models.
2. A folder named Scripts that contains two Python scripts that support the two
script tools in the toolboxes.
3. A scratch geodatabase that will be utilized by the simplification tools for storing
intermediate data, named scratch.gdb
 1. This geodatabase also contains three important template datasets,
EvaluationTemplate, StudyArea, and the table SystemDetails.
4. A tutorial geodatabase with sample data from a groundwater evaluation and
backups of the scratch geodatabase datasets, named Tutorial.gdb
5. An ArcGIS custom toolbox for version 10.1/10.2, named
GeodesignWorkshop_v10_2.tbx
6. An ArcGIS custom toolbox for version 10.3, named
GeodesignWorkshop_v10_3.tbx
7. A template MXD you may copy to create your own, named
EvaluationSimplification_Template.mxd
8. This tutorial (not shown in ArcCatalog).

The tools in both toolboxes are set to use relative paths, so they should reference any
support files needed for their operation already regardless of where you unzip the
folder. That said, **do not move the folders, toolboxes, or geodatabases from their**
**current relative locations to each other, since many of the tools rely on relative paths to**
**certain datasets**. The functionality within each of the two toolboxes should be identical,
so use the one appropriate for your version of ArcGIS – 10.1 users should use the 10.2
toolbox. This tutorial will use the 10.2 toolbox, but the workflow is identical for 10.3.