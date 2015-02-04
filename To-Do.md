Add load/save logic for menu items.

Fix legend layout, various problems: too narrow, layout wrt header quirky, etc.

Create a shim to read the data from various sources including local disk (for development or plugin) or remote server via REST.

Package as Chrome app.
  * On app startup read last saved radar. 

Ditto for saving data.

Clean up redrawing logic, current scheme redraws whole radar each time.

Compare to Radar feature: Choose a different radar and added or changed targets from comparison are highlighted.

Firefox port: Work around for svg text centering bug that doesn't vercially center text in radar blips.

Each quadrant list in the legend should be dragable and placed anywhere on the view.