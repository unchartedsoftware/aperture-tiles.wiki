* **Aperture**

* **Pyramid** or **Tile Set**

  A *pyramid* is a group of tiles of a general area.  A pyramid is composed of several *levels*.

* **Level**

  A *level* of a *pyramid* is a group of abutting, non-overlapping tiles, all at the same resolution.  Theoretically, they should cover the entirety of the area of view of the pyramid, but in practice, blank tiles can be left out.

* **Tile**

  A *tile* contains a two-dimensional array of *bins*, covering a contiguous, square area of the data domain.

* **Bin**

  A *bin* is the smallest unit of the data set.  Each bin represents a given area of the input domain, and contains a summary of the data over that area.

* **Projection**

  The *projection* is the transformation used between raw data values and coordinates used when picturing the data.  The two values we see most commonly are:

  * EPSG:4236 - the identity projection.  The values in the raw data are used directly.
  * EPSG:900913 - otherwise known as the *web mercator* or *[spherical mercator](http://docs.openlayers.org/library/spherical_mercator.html)* projection.  This is used to transform raw longitude/latitude values into cartesian coordinates.  It is valid between -85.0511 and 85.0511 degrees latitude.<br>
    Note - according to the reference above, we should probably be using EPSG:3857 instead of EPSG:900913

  Other possibilities might include logarithmic scaling, or scaling by the number of standard deviations from the mean.

* **Tiling Scheme**

  The *tiling scheme* refers to the way bins are arrange in tiles, and the way tiles are arranged across the data domain.  We typically use [TMS](http://wiki.osgeo.org/wiki/Tile_Map_Service_Specification#TileMap_Diagram) to specify the arrangement of tiles.  We arrange bins within a tile in the opposite Y direction (so that (0, 0) is the upper left corner, rather than the lower left), however, so as to better agree with graphics display systems.  Otherwise, we would need to flip tiles before displaying them.

* **Aggregation Function**

  In order to transform raw data into tiles, the system needs to know how to combine data in a meaningful way.  We use an *aggregation function* to do this.  The *aggregation function* is merely a function that takes the data pairwise and somehow combines them.  Often, this is a simple sum, but minimum value, maximum value, average, and a host of other things are possible, including functions defined on non-numeric data.

----------
[Up](Aperture-Tile-Based-Visual-Analytics)