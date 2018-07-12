This document outlines a plan for improving the points we return for polygons sourced from OpenStreetMap.

### history

Pelias returns a point value for each row in the results. Some of these features were originally sourced from non-point geometry types such as linestrings and polygons.

Many buildings and campuses in OpenStreetMap are modelled as a 'way'. In order to use these geometries, we must first compute a single point which can be used to represent that shape.

At the time of writing, we are using [this algorithm](https://github.com/paulmach/go.geo/issues/23) to compute the centroid calculation for polygons.

There are several options for computing the centre of a polygon (ie. no single 'correct' answer exists).

The one we currently use is a 'centre of gravity' algorithm which uses a spherical model to avoid projection errors for larger geometries.

This algorithm is used for all closed ways, regardless of their tags.

Non-closed ways (such as roads) we use a basic algorithm which simply returns the midpoint along the line.

### issues

There are three major issues with this approach:

1. The centre of mass for a large feature (such as airports) can be very far from their boundary. If it's too far from the road network it becomes unusable by routing/navigation software.

2. The centre of mass does not indicate where a pedestrian should enter the building, and could potentially send someone to the wrong side of a building. An equidistant centroid offers no guidance as to which side is preferable to approach.

3. The algorithm gives all vertices of the polygon equal weighting, regardless of whether the vertex is contributing to the shape or not.

### solutions

We can improve the point which is selected for polygons using a combination of approaches.

Manual entry will be preferred over algorithmic computation where available.

New algorithms can be used to produce better results in some instances.

Listed in order of preference:

1. Use the OSM [entrance tag](https://wiki.openstreetmap.org/wiki/Key:entrance) where available, giving consideration to how the entrance is classified (ie. `entrance=main` or `wheelchair=yes`).

2. Modify the 'centre of gravity' algorithm to produce visually centred centroids.

3. Use the interpolated street address where available. Alternatively, project this point back on to the shape in order to indicate the preferred side of the building for an approach.

4. Use an 'overrides file' which is applied at runtime. Note this is the least preferable option as it would need to be managed and kept up-to-date, the same functionality could likely be achieved with 1.

### Test cases

The following venues are used as test cases:

1. https://www.openstreetmap.org/way/35969760 - Oregon Zoo
2. https://www.openstreetmap.org/way/321383108 - Hillsboro Brookwood Library
3. https://www.openstreetmap.org/way/59581827 - Portland International Airport
4. https://www.openstreetmap.org/way/57692206 - OSHU Hospital
5. https://www.openstreetmap.org/way/451267591 - Lloyd Center (mall)

- https://gist.github.com/missinglink/01312677b057dcff13a676f7ebfc1ad3
