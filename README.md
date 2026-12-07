# EX No.5.1.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE:07/12/2026

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

STEP-1: Initialize a New Design Workspace
Launch Autodesk Fusion 360 from your desktop or start menu and wait for the default Design workspace to load.

Click on the File menu in the top-left corner and select New Design (or press Ctrl + N on Windows / Cmd + N on Mac) to open a clean, untitled modeling canvas.

Verify your document units in the browser tree on the left (expand Document Settings and ensure units are set to mm or as specified in the input drawing).

STEP-2: Enter the Sketching Environment & Select a Reference Plane
Navigate to the Solid tab on the top toolbar, locate the Create panel, and click the Create Sketch icon.

Three orthogonal origin planes (XY, XZ, and YZ) will appear at the center of the workspace.

Click on the desired reference plane (such as the XY top plane or XZ front plane, depending on the orientation of the base profile in the input drawing) to align the camera orthogonally to the sketch grid.

STEP-3: Draw, Refine, and Constrain the 2D Base Profile
Use the 2-Point Rectangle, Line (L), and Center Diameter Circle (C) tools from the Create menu to sketch the outer boundary, cutouts, and internal hole features shown in the input figure.

Apply geometric constraints (such as Horizontal/Vertical, Coincident, Concentric, and Tangent) to lock the symmetry and alignment of the profile relative to the origin point.

Select the Sketch Dimension (D) tool to assign exact lengths, widths, radii, and hole diameters as per the engineering drawing until all sketch geometry turns black (fully constrained).

Use the Trim (T) tool under the Modify menu to remove any overlapping or unwanted construction segments so that a clean, closed blue-shaded profile remains.

Click Finish Sketch on the right side of the toolbar to exit the 2D sketch mode and return to the 3D workspace.

STEP-4: Convert the 2D Sketch into a 3D Solid Model
Select the Extrude (E) tool from the Create panel in the Solid tab.

Click inside the closed 2D profile(s) you just created to select them as the extrusion geometry.

In the Extrude dialog box, specify the Direction (One Side or Symmetric), enter the exact Distance (thickness/height) specified in the input drawing, and ensure the Operation is set to New Body, then click OK.

For additional stepped features, ribs, slots, or through-holes on different faces of the solid:

Select the target planar face of the 3D body and click Create Sketch.

Draw and dimension the secondary 2D feature, click Finish Sketch, and use Extrude with Operation set to Join (to add material) or Cut (to remove material).

Save your 3D model (Ctrl + S) into your project folder before generating drawings, as Fusion 360 requires a saved design to create 2D orthographic projections.

STEP-5: Switch from Design Workspace to Drawing Workspace
Click the Workspace Switcher dropdown menu in the top-left corner (currently displaying Design).

Hover over Drawing and select From Design from the submenu.

In the Create Drawing dialog box:

Ensure Contents is set to Full Assembly (or the required visible bodies).

Choose Create New for the drawing, select the standard (ISO or ASME), set Units to mm, and pick an appropriate Sheet Size (such as A3 or A4), then click OK.

Fusion 360 will open a new 2D drafting sheet tab with the Base View placement tool active.

STEP-6: Place the Base View & Generate Orthographic Projections
Place the Base (Front) View:

Move your cursor onto the drawing sheet to position the primary front view of the model.

In the Drawing View dialog box on the right, adjust the Orientation (e.g., Front), Style (such as Visible and Hidden Edges), and Scale (e.g., 1:1 or 1:2) so the views fit neatly on the sheet, then click on the sheet and press OK.

Generate Projected Orthographic Views:

Click the Projected View icon in the Create panel of the Drawing toolbar.

Click on the placed Base View as the parent view.

Drag your cursor downward (for First Angle Projection) or upward (for Third Angle Projection) to place the Top View, and drag horizontally to the side to place the Side View (Left/Right).

You can also drag diagonally to place an Isometric View in the corner of the sheet for visual reference, then press Enter or click the green checkmark to confirm all projected views.

Add Centerlines & Dimensions (Optional/Recommended):

Use Center Mark and Centerline under the Geometry menu to mark circular holes and axes of symmetry.

Use the Dimension (D) tool to add key overall length, width, height, and diameter dimensions to verify the orthographic layout.

## INPUT
![image](https://user-images.githubusercontent.com/113594316/199408705-ed302b2a-90c3-41c0-9cc4-791a93366e2a.png)

## OUTPUT
<img width="1222" height="856" alt="5 1" src="https://github.com/user-attachments/assets/36912f79-52a2-4022-aa9c-cb906a1a6478" />


## RESULT:
Thus, the given 3D model is converted into orthographic view.


