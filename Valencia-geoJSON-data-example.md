Here's an example of geoJSON data exported file. This data will follow the geoJSON format specification.
SRS is response in in WGS84.

'''json
{
 "features" : [
  {
   "type" : "Feature",
   "properties" : 
   {
    "Building" : { "id" : "e63d248a-6796-4123-ba69-a3b080f7bc47" },
    "measuredHeight" : { "uom" : "#m", "value" : "18" },
    "name" : { "value" : "c9e2a141-6aaa-4dad-a869-ee9bd7a4dc4f" },
    "storeysAboveGround" : { "value" : "5" },
    "storeysBelowGround" : { "value" : "0" },
    "yearOfConstruction" : { "value" : "1985" }
   },
   "geometry" : 
   {
     "type" : "MultiPolygon",
     "coordinates" : 
     [
      [
       [
         [-0.39696, 39.4814],
         [-0.396962, 39.4814],
         [-0.396906, 39.4814],
         [-0.396893, 39.4814],
         [-0.396949, 39.4814],
         [-0.396955, 39.4814],
         [-0.39696, 39.4814]
       ]
      ]
     ]
    }
  } 
 ]
} 
'''