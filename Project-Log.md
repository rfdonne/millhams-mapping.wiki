# June/ July 2016
Start of port of mapping data from mapping application previously used, Mapmaker Gratis.  Mapmaker Gratis is a free version of proprietary software which was used for several years, but now perceived to lack the functionality required to extend the mapping function to provide representation of other types of project data.  The vector files were exported from Mapmaker Gratis via dxf files, from the proprietary dra files used by Mapmaker to the universally-used ESRI shapefiles recognised by QGIS.  In many ways, dra files are more compact than shapefiles and can contain mixed point, line and polygon features whereas shapefiles are specific to a particular type of vector data and each so-called shapefile is a group of three files.  In general, the porting of the vector data was successful with some re-plotting carried out when a particular feature did not appear correctly.

Vector data includes the following layers:

Pits:  position of the excavations (polygonal)

Structures: representation of any upstanding structures on site, such as buildings and walls, or underground such as drains (polygonal)

Surfaces: representation of hard surfaces encountered on site, such as paving, cobbles, concrete paths (polygonal)

Boundaries: representation of site boundaries, between land compartments or between land.water (line).

Following the import of vector data, image data, including the basemap and pit image data were carried across and re-georeferenced where necessary in QGIS.  One problem which arose was the generation of very large raster files which proved inconvenient when archiving and sharing the project online.  The files were shrunk to reasonable sizes without any apparent loss of quality in the image by using Raster>Conversion>Translate (convert format).  The conversion input box requires selection of the Input Layer (via the Browse.. button), selection of the Output file (via the Browse.. button to select the directory and then either selecting or inputting the output file). To perform the translation to a smaller file size, check the 'Creation Options' box and from the dropdown options menu, choose 'High compression' - it was found that 'JPEG' compression produced undesirable artefacts in the resulting image.