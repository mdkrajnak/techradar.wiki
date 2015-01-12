Update the entry key when the technology name is changed.
  * Consider automatically creating key and text ids for cross reference and update purposes.
  * A robust data flow system would automatically handle this.


Unique technology names
  * When entry is updated make sure name is no duplicate, and if it is, append a counter.  
  * Counter should be max of highest counter in current data set.  
  * Should replace current mechanism for new tech entry.

Data bindings: legend, quadrant titles, title.

Change CSS for legend so it does not "wrap", should scroll right if gets too long.

Create a shim to read the data from various sources including local disk (for development or plugin) or remote server via REST.

Ditto for saving data.

Clean up redrawing logic, current scheme redraws whole radar each time.

Drag/reposition legends.

Make data flow more reactive.

Compare to Radar feature: Choose a different radar and added or changed targets from comparison are highlighted.
