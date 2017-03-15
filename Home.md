# geoscatter API Documentation
 

## GeoScatter  

### Methods  


***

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

  


***


```python
'''
shows the map
'''
def showMap(self):
```  
  

***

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
* s
    * the size of the points in pixels
* marker
    * the shape of the points
        * for more information see matplotlib's [marker](http://matplotlib.org/api/markers_api.html) documentation
* edgecolors
    * the border of the points
        * for more information see matplotlib's [scatter plot](http://matplotlib.org/devdocs/api/_as_gen/matplotlib.axes.Axes.scatter.html) documentation
* alpha
    * the transparency of the points, from 0.0-1.0


***



```python
'''
add heatmap to the map
'''
def addHeatmap(self, colorscheme = "coolwarm", alpha = .3, bw = 10.0):
```
* colorscheme
    * the colorscheme of the heatmap
        * for more information see matplotlib's [colorscheme](http://matplotlib.org/examples/color/colormaps_reference.html) documentation
* alpha
    * the transparency of the heatmap, from 0.0-1.0
* bw
    * the bandwidth used with the kernel density estimation
        * the higher the bandwidth, the smoother the heatmap


***


## GeoPoint

### Attributes
* latitude
    * the latitude of the point (float)
* longitude
    * the longitude of the point (float)
* magnitude
    * the size of the point

### Methods

***

```python
'''
initialize GeoPoint
'''
def __init__(self, lat, lon):
```
* lat
    * the latitude of the point (float)
* lon
    * the longitude of the point (float)


***
