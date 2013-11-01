# Julia Set Example

In this example, we will work through display of a single data set from 
beginning to end.  For the purposes of this example, our data set will 
be a [Julia set](http://en.wikipedia.org/wiki/Julia_set).  It is, of 
course, not real data set, but it displays features of interest at all 
zoom levels, which is the prime characteristic of real data sets we hope
to address in Aperture-Tiles - so it's good enough for us.

## Generating the data

Since we don't want to ship with a huge file full of data, we instead ship
with a program that can generate the data.  In the tile-generation project,
there is a JuliaSetGenerator object.  If you have built everything properly, 
then from the root of the tile-generation project, just type:

    mkdir datasets
    scripts/spark-run com.oculusinfo.tilegen.examples.datagen.JuliaSetGenerator -real -0.8 -imag 0.156 -output  datasets/julia_-0.8_0.156

Though it does so in a rather stupid way, this generates data about a Julia 
set with the complex parameter -0.8 + 0.156i.  It's rather stupid in that it
just generates picks a huge number of random points, and determines, for each
of them, how fast the Julia set polynomial blows up.  Of course, ideally, if 
one were trying to show Julia sets, one would methodically pick each point on 
the required tiles, but we're not trying to display Julia sets, we're trying to 
display tiling.

## Creating the tile set

We have already created a configuration file for binning the julia set data.
It is in tile-generation/data/julia.bd.  It is almost entirely ready for you 
to run it.  Let's go over the sections of this file.

    # spark connection details
    spark.connection.url=local
    spark.connection.home=/srv/software/spark-0.7.2

This section tells Spark how to run. The first tells Spark in what mode to 
run, the second, where to find the spark installation.  You will need to 
change the second as appropriate to your machine, but the first should be 
fine for this example.  For future reference, though, these two parameters 
are the first and third arguments to the SparkContext initializer; see 
Spark documentation for details.

    # general i/o properties
    oculus.tileio.type=file
    oculus.binning.name=tilesets/julia_-0.8_0.156
    oculus.binning.source.location=file:///datasets/julia_-0.8_0.156
    oculus.binning.separator=\t

This section describes where the data comes from, and where the tile set 
should go.  The first parameter describes which general i/o module to use
for writing tiles - in this case, it writes tiles to the local file system.
The second describes the location that module uses to write the files 
within that system - in the case of the file system, just the subdirectory
into which to put them.  The third gives the location from whence to get 
the raw data, as a standard URL.  **You'll have to change this parameter to 
match the directory structure on your file system**.  The fourth indicates 
what regular expression to use to recognize the boundary between fields in 
the data set.

    # Describe the fields of this data set
    # x coordinate
    oculus.binning.parsing.x.index=0
    # y coordinate
    oculus.binning.parsing.y.index=1
    # the number of iterations for the julia set function to explode
    oculus.binning.parsing.v.index=2
    oculus.binning.parsing.v.fieldAggregation=min

This section describes the fields available within the data set.  Most of
it is commented internally, except the field aggregation.  The field 
aggregation is only actually used for output fields, and describes (duh!)
how values from multiple data points in the same bin are to be aggregated 
together to come up with a single value for the bin.  In this case, the 
minimum of all values seen is used.  The default, if this is left out, is 
a simple sum.

    oculus.binning.projection=EPSG:4326
    oculus.binning.xField=x
    oculus.binning.yField=y
    oculus.binning.valueField=v
    oculus.binning.levels.0=0,1
    oculus.binning.levels.1=2
    oculus.binning.levels.2=3
    oculus.binning.levels.3=4
    oculus.binning.levels.4=5

This section describes what data to use aggregate, and how to bin it. In 
typical usage, this section would be in its own file, but for the purposes
of this example, because it is a simple one, we combine it into the main 
file. In a more complex example, one could have multiple files, each 
describing a pair or trio of values to bin independently, but from the 
same original data file - say, one might bin time vs. total value, whereas 
another might bin time vs. number of transactions.

The xField is the field of the data (described in the previous section) 
used as the x axis for all tiles; similarly, the yField names the field 
used as the y axis.  The valueField names the field whose value will get
aggregated over each bin to determine its value; if omitted, a simple 
count of records in that bin is used.

Finally, the various levels are the levels to bin in each pass.  The raw 
data gets cached in memory between passes, but within a pass, the system 
can only handle so much data at a time.  Typically, we see lower-numbered
levels (which correspond to looking at the data from a very broad 
perspective) to require far fewer resources than detailed levels, and it 
is often possible, on even a modest cluster, to do a large number of 
broad levels in the same time it takes to do one.

Now that we have our configuration file described, it remains only to run 
it.  To run it, just type:

    scripts/spark-run com.oculusinfo.tilegen.examples.apps.CSVBinner -d data/julia.bd data/julia.bd

The -d option tells it that the following file is "default properties file" -
i.e., a base file.  Subsequent files are individual binning files.  In this 
case, the two happen to be the same, of course.

Running the tiling will take a while on a single-node cluster, like we've set
it up to use (in the spark.connection.url line).

## Displaying the tiles

The project should be set up already to display the tiles, just not where you 
put them.  The files tile-service/src/main/resources/tile.properties and 
tile-service/src/main/webapp/WEB-INF/web.xml tell the tile server where to look
for its data.  We ship with it expected the data on the file system (as we 
wrote it), but in d:/Data/.  You can either move your data there, or change the 
location.  Then rebuild the tile service and the tile client, copy the war into 
your favorite web server, and run it.  Assuming you're set up like we are, you
would point your browser at http://localhost:8080/tile-client/map.html, and 
voila! Instant julia set!

Sadly, this last bit doesn't quite work yet - I've a bug to fix to let it display
non-geographic data.  But as soon as I fix that bug, I'll upload the whole project,
and you'll actually be able to follow these instructions!