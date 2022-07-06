Welcome to the ServerExp wiki!
For calculating  distance between user selected location and LOTR's movie locations Im using haversine module.
The haversine formula determines distance between two coordinates of points on a sphere.
Haversine formula( from https://www.movable-type.co.uk/scripts/latlong.html):

a = sin²(Δφ/2) + cos φ1 ⋅ cos φ2 ⋅ sin²(Δλ/2)

c = 2 ⋅ atan2( √a, √(1−a) )

d = R ⋅ c

where  φ is latitude, λ is longitude, R is earth’s radius (mean radius = 6,371km).








