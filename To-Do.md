Add navicon with load/save menu.

Rearrange legends, break single legend list into 4 and arrange around radar.

Clean up data bindings for entry name changes: legend->data->radar.

Clean up data binding of entry locations and new entries: radar->data->legend.

Change CSS for legend so it does not "wrap", should scroll right if gets too long.

Create a shim to read the data from various sources including local disk (for development or plugin) or remote server via REST.

Package as Chrome app.
  * On app startup read last saved radar. 

Ditto for saving data.

Clean up redrawing logic, current scheme redraws whole radar each time.

Compare to Radar feature: Choose a different radar and added or changed targets from comparison are highlighted.

Firefox port: Work around for svg text centering bug that doesn't vercially center text in radar blips.

Each quadrant list in the legend should be dragable and placed anywhere on the view.