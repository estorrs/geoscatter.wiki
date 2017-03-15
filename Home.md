# geoscatter API

## Methods

```python
def __init__(self, apiKey, cPoint, zoom=7, imgSize=256, mapLabels=False):
```
    * apiKey
        * a valid google static maps API key
    * cPoint
        * a GeoPoint about which the map is centered
    * zoom
        * the zoom level of the map.
            * 1: Global
            * 5: Continent
            * 10: Regional
            * 15: City
    * imgSize
        * the width and height of the image
    * mapLabels
        * whether map labels are displayed on the map



