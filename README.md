# Any City 3D

Type any place and get a 3D model of it that you can orbit or drive through.

Open `index.html` in a browser (no build step, no install). It needs an internet
connection: Three.js loads from unpkg, the place search uses Nominatim, and the
map data comes from the public Overpass servers.

- **Bundled map:** the 300 Feet Road in Dhaka (Purbachal Expressway, about 12 km, named "July 36 Expressway" in the
  map data) ships in `maps/` and opens at once when the page is served from a website. It is the default view.
- **Search:** a place name, an address, or `lat, lon`. Choose a 400 m, 700 m or 1 km area.
- **Explore:** drag to orbit, scroll to zoom, right-drag to pan.
- **Drive:** W A S D or arrow keys, Space for the handbrake, R to return to the road, Esc to go back to the overview.
- **Walk:** W A S D to move, Shift to run, Space to jump, mouse to look (click the view to capture the mouse, or drag).
- **Fight:** click or J to punch, right-click or K to kick. Pedestrians either run or fight back, and the ones in red
  shirts (red dots on the minimap) pick fights with you. Your health refills when you stay out of trouble.
- **Car and bike:** a car and a motorbike are parked at the start. F gets you on or off whichever is next to you,
  or use the Drive and Ride bike buttons. Traffic includes motorbikes too.
- **Night:** the Night button or N.
- **Share:** the address bar updates to `#lat,lon,radius`, which reopens the same place.

The look is generated in the browser, with no texture or model files: facades with framed windows, shopfronts,
curtain walls and rooftop tanks; mottled ground and worn asphalt; pavements and lane paint; moving water; a sky
with clouds, sun, moon and stars; street lamps that light the road at night; and shaped cars and trees.

Buildings are extruded from their mapped outlines, using the mapped height or
floor count where there is one and an estimate otherwise. Landmarks therefore
appear as plain blocks, and sparsely mapped places look sparse.

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0.
