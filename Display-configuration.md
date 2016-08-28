# Position / Scale

By default, Vessel Viewer automatically positions and scales the render so that it is displayed in its entirety. If so desired (but not recommended), this behavior can be disabled and the craft can be positioned manually.

Vessel Viewer also attemts to center the root part of a vessel (usually the command pod) to the middle of the screen. For some crafts, it might be preferable to turn this off.

# Orientation / Rotation

By default, the vessel is shown from the side. While this is fine for most rockets, there might be cases where a top view would be preferred, the wiew from the other side might show more of the craft or the craft might be simply too complex for a static image to properly convey it. Therefore, the following craft orientation modes are supplied:

* XY,XZ,YZ - View lies along one of the axes of the vessels coordinate system.
* Isometric - View is still static but rotated to display the craft from an angle.
* Relative - **EXPERIMENTAL**. Craft is displayed relative to the surface of the celestial object it is in the sphere of influence of.
* Real - Vessel is oriented as it is seen from the universal coordinate system.

In XY,XZ,YZ and isometric modes, spin can also be applied to the render. This makes it possible to view the craft from all angles. Also, looks sweet.

# Latency

Since for larger crafts (~>= Kerbal X) Vessel Viewer can cause a significant performance hit, latency mode allows Vessel Viewer to only render once per X frames. The default option is low. The options translate as follows:

* None: render every frame
* Low: render every third frame
* Medium: render every tenth frame
* High: render every thirtieth frame
* Obscene: render every seventy-fifth frame

Keep in mind this will still result in a stutter caused by the longer draw time of that particular frame. It is therefore recommended not to use the Vessel Viewer display until the craft has staged to a manageable size.