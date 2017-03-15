# geoscatter API
 

## GeoScatter


### Methods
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


```python
'''
add points to the map
'''
def addPoints(self, pts, c='b', s=2, marker="o", edgecolors="none", alpha=1.0):
```

* pts
    * can be either: 
        * a list of GeoPoints to plot
    * a file name
        * the name of a file that has two or three fields separated by commas or tabs.  If the file has two fields the fields are latitude followed by longitude.  If the file has three fields the fields are latitude, longitude, and point size 
* c
    * the color of the points
        * for more information see matplotlib's [color](http://matplotlib.org/examples/color/colormaps_reference.html) documentation 
