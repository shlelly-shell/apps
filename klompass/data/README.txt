KLOMPASS TOILET LIST
Data as of 28 November 2026. 1155 toilets, 590 of them in and around Munich.
Licence and sources: LICENSE.txt. Please read it before you pass the data on.
Questions and corrections: smallappshelp@icloud.com

toilets.json   the list exactly as it is in the app, UTF-8, an array of records
places.json    places for the search in the app: n name, k kind, m municipality,
               c canton, land or country, lat, lon, r rank (1 = most important)

FIELDS OF A TOILET
null always means "not known". An unknown price is never given as free.
id, osm_id       osm_id is the OpenStreetMap object: n node, w way, r relation
name, town, country, lat, lon (WGS 84), kind (station, park, shop, ...)
area             sargans or muenchen; district is the city district
place_note       how to find it
access           public, customers, key or unknown
paid             true: costs something, false: free
price_chf        price in Swiss francs, 0 = free
price_eur        the same in euros, for Munich
pay              ways to pay that are known
hours            opening hours in the notation of OpenStreetMap
wheelchair       yes, limited or no
eurokey, changing_table, water (drinking water)   true or false
verdict          osm_only: only OpenStreetMap has it; confirmed: a second
                 source too; new: not in OpenStreetMap
osm_updated      last edit in OpenStreetMap; checked: day of our own check
sources          web addresses of the sources
*_note, note     notes in English, the same with _de in German

WALKING NETWORK
The app also holds walk-muenchen.bin and walk.bin: the paths and
roads for walking routes, made from OpenStreetMap data (through Overture Maps
Foundation) and terrain heights. They are under the ODbL too, © OpenStreetMap
contributors. Heights: produced using Copernicus data and information funded by
the European Union - EU-DEM layers; tiles: Terrain Tiles (Tilezen Joerd).
Not in this folder because of the size: write to the address above and
you get the files of the current version and a description of the format, free
of charge.
