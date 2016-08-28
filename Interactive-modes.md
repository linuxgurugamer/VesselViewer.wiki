# Interactive modes

Interactive modes are used to affect the craft in some way, such as triggering actions or transferring resources.

Currently, the only interactive mode avaiable is the Part selector.

## Part selector

### Tree traversal mode

In tree traversal mode, parts are selected by travelling on the internal part tree that represents a vessel in KSP. As such, in order to trigger actions on an engine on the bottom of a vessel, you have to travel through every part inbetween the root part of a vessel and said engine.

[[images/rpm/ps_traversal.png]]

Magenta is the root part. Green is the currently selected part. Yellow are the parts on the path between the root part and the selected part.

[[images/rpm/ps_symmetry.png]]

If symmetry mode is enabled, any symmetry counterparts to the selected part will also be affected (and will render as dark green).

[[images/rpm/ps_zoom.png]]

If zooming is enabled, the screen will zoom in on the currently selected part. If symmetry is also enabled, it will instead zoom on the collection of parts in a given symmetry group.