- [x] Rotate (expose from qgis API, optional point for centre)
- [ ] ~~Extrude (expose from qgis API)~~ (QgsGeometry::extrude is not robust, and breaks for simple cases)
- [x] Segmentize (expose from qgis API, one alg for each mode)
- [ ] Line to curve (desegmentize - port from postgis)
- [ ] sample raster at points
- [ ] drape raster to z/m
- [ ] point cluster (e.g. dbscan from turf/mapbox)
- [ ] photos to points (extracts geotag from photo, creates point layer)

Tricky stuff in qgis
- [ ] linear referencing (single point per feature??? How to handle linework?)
- [ ] nearest- type joins. E.g. line to nearest feature
