# Project Overview
This is an interactive 3D map visualization for The Legend of Zelda: Tears of the Kingdom, built with THREE.js and 3d-force-graph. The application renders game locations as a 3D node network where users can freely navigate between nodes, or use a drop down menu to find the nearest node (selected by type) to their current location. By rotating the graph, you can clearly make out the different map layers (Surface, Sky, Depths). Map data is publicly available at `https://www.zeldadungeon.net/maps/totk/markers/`.

## Demo
Wait a few seconds for the demo to load below...
![zelda interactive graph](zelda-interactive-graph.gif)

# Interaction Patterns
- **Node Selection**: Click zooms camera to node position with 40-unit distance calculation
- **Hover Effects**: Highlights connected nodes and links in the network
- **Category Navigation**: Dropdown finds nearest node in selected category from current camera position

# Visualization System
- **Node Generation**: Each marker becomes a 3D node with coordinates `x: coords[0], y: coords[1], z: elv`
- **Icon Mapping**: Icons are loaded as THREE.js sprites from `map/icons/` directory using the layer's icon.url
- **Grouping**: Nodes are grouped by category name (converted to uppercase) for visual organization
- **Linking**: Links are selectively created between nodes of the same group (controlled by `linkCategories` array)

# Performance Considerations
- **Lazy Loading**: Icons loaded on-demand via THREE.TextureLoader
- **Link Optimization**: Only specific categories generate inter-node links (currently just 'Hinox')
- **Zoom Levels**: Markers support minZoom/maxZoom properties for level-of-detail control


