# geoscatter API
 

## GeoScatter


### Methods
* [__init__(self, apiKey, cPoint, zoom=7, imgSize=256, mapLabels=False):](#__init__)
* showMap()


#### __init__
```python
'''
initialize GeoScatter
'''
def __init__(self, apiKey, cPoint, zoom=7, imgSize=256, mapLabels=False):
```
* apiKey
	* a valid google static maps API key
* cPoint
	* a GeoPoint about which the map is centered
* zoom
	* the zoom level of the map.
		* Global
		* Continent
		* Regional
		* City
* imgSize
	* the width and height of the image
* mapLabels
	* whether map labels are displayed on the map


```python
'''
show the map
'''
def showMap(self):
```

