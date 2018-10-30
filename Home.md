 * Calculate roadway angle of all adjacent lines
   * The shapefile contains a series of rows with data similar to a GeoJSON
LineString or Multi-LineString and other information like the name of the road and
the milepost that it begins and ends at
   * Each set of adjacent lines defines an angle
c. Parallel lines have an angle of 0 degrees
d. Perpendicular lines have an angle of 90 degrees
e. The output of this step is the angle for each set of adjacent lines
2. Determine angle threshold that identifies a curve
a. The histogram of all of these angles should be bi-modal with a large spike for
straight roads and then a large/fat hump for the curves
b. Determining the threshold that identifies adjacent lines as a curve can be done
using a method like Otsu's threshold to optimally divide this bi-modal distribution
c. The output of this step is the threshold
3. Flag all lines that are above the curve threshold
a. Every set of adjacent lines with an angle above the threshold is marked as a
curve
b. Both lines are included
c. The output of this step is the lines with a curve flag applied
4. Merge adjacent curve lines into a single curve
a. If there are lines A B C D E F G H I and A B C and E F G H are all marked as
curve, then there should be 2 curves output. The first is the lines A B C and the
second is the lines E F G H
b. Each curve should have a unique id
c. Each curve needs to include corresponding columns from the shapefile and the
begin/end extents of the milepost column that correspond with the
LineString/Multi-LineString
d. The output of this step is the lines with a curve id applied and that field empty for
those where the curve flag is flag
5. Calculate the Minimum Radius of each curve
a. The Minimum Radius is the radius of the smallest circle that could fit in that curve
b. The circle should be relative to the points that define the lines and not the lines
themselves
c. The output of this step is the radius being added to each of the curves
Each of these outputs can be either a shapefile with the added data or a CSV with all of the data
from the shapefile in a file readable by Excel.
