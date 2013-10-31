# Frequently Asked Questions

1. Why is the ordering of tiles opposite from that of bins within a tile on the Y axis?

    We try order tiles according web standard, TMS, for easy interoperability - i.e., so we could display tiles from a web map server if we wished.   However, most servers out there display images, not serve data.  Because we are serving data, we have an extra thing we must order, the bins.

    We order the bins with the Y axis reversed from the standard mathematical convention because that is the way most displays work.  When we draw to a screen, the graphic system expects the coordinate (0, 0) to refer to the top left corner, not the bottom left.  If we were to keep the same order with bins as we do with tiles, we would have to flip every tile before rendering it.

    In servers that display images, they essentially have this reversal too - the pixels in the image are referenced the same way we reference our bins.  One simply never notices that.


----------
[Up](Aperture-Tile-Based-Visual-Analytics)