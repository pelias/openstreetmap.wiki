## OSM Data Import

### non-negotiables
Currently we throw away any item that doesn't have `type`, `id`, `lat`, `lon`, and `name`.


### `name`
We import a whole list of name tags to populate the `name` object in our doc:
* `name` => _`name.default`_
* `loc_name` => _`name.local`_
* `alt_name` => _`name.alternative`_
* `int_name` => _`name.international`_
* `nat_name` => _`name.national`_
* `official_name` => _`name.official`_
* `old_name` => _`name.old`_
* `reg_name` => _`name.regional`_
* `short_name` => _`name.short`_
* `sorting_name` => _`name.sorting`_
* `name.<language>` currently only extracting languages found in this [list](https://raw.githubusercontent.com/wooorm/iso-639-3/master/data/iso-639-3.json)

### `address`
We are importing the following tags into our address structure (where available):
* `addr:housename` => _`address.name`_
* `addr:housenumber` => _`address.number`_
* `addr:street` => _`address.street`_
* `naptan:Street` => _`address.street`_
* `addr:postcode` => _`address.zip`_
* `postal_code` => _`address.zip`_

Considering importing these in the future, but it's not 100% clear they are needed:
* `addr:state`
* `addr:city`
* `addr:country`


### `category`
Category mapping can be seen [here](https://github.com/pelias/openstreetmap/blob/master/config/category_map.js)
Details on these features can be found [here](http://wiki.openstreetmap.org/wiki/Map_Features)
There is no way to guarantee category tags are present where they should be or valid if present.

Here's the default list of tags we currently import from pbf files:

```javascript
var tags = [
  'addr:housenumber+addr:street',
  'amenity+name',
  'building+name',
  'shop+name',
  'office+name',
  'public_transport+name',
  'cuisine+name',
  'railway+name',
  'sport+name',
  'natural+name',
  'tourism+name',
  'leisure+name',
  'historic+name',
  'man_made+name',
  'landuse+name',
  'waterway+name',
  'aerialway+name',
  'aeroway+name',
  'craft+name',
  'military+name'
];
```
