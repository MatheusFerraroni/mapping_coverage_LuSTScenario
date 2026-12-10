# Coverage maps for the LuST traffic scenario

[coverages.zip](coverages.zip) contains 62,790 files for the Luxembourg SUMO Traffic scenario. Each sampled location has a coordinate pair in its filename and a geometry in Well-Known Text (WKT).

To inspect one polygon without extracting the collection, run

```sh
unzip -p coverages.zip coverages/11240_9488.wkt
```

The first vertex in this example is `(11442, 9488)`. Keep the coordinates in the scenario's frame when overlaying the polygons on a road network. The repository supplies no projection definition or script for regenerating the coverage.
