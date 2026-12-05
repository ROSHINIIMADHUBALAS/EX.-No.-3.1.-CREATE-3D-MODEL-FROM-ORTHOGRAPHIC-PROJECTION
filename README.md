# EX. No.3.1. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE:02/11/26

## Aim
To create a 3D solid model and generate the 2D orthographic engineering drawing (Front, Top, and Side views) with complete dimensions of a Fork End using CAD modeling software (Autodesk Inventor / SolidWorks).


## System Requirements
- Operating System: Windows 10 / 11 (64-bit)
- CAD Software: Autodesk Inventor Professional / SolidWorks / AutoCAD 3D
- Processor: Intel Core i5 / AMD Ryzen 5 (or higher)
- RAM: Minimum 8 GB (16 GB recommended)
- Graphics: Dedicated GPU with DirectX 11/12 support
- Display Resolution: 1920 × 1080 (Full HD)

## PROCEDURE

## Step 1: Creating the Initial U-Profile Sketch
- Open Autodesk Fusion and create a new design file.
- Select the Design workspace, verify the document units are set to millimeters (mm), and choose the Create Sketch command.
- Select the XY plane as the primary sketching plane for the top profile.
- Identify the origin and coordinate axes as reference points to align the component symmetrically.
- Select the Line tool to construct the outer U-shaped boundary measuring 52 mm in length and 40 mm in total width.
- Draw the inner rectangular slot with an 18 mm opening width and 41 mm depth, leaving two parallel prongs of 11 mm thickness each and a rear wall thickness of 11 mm.
- Apply collinear, perpendicular, and symmetric geometric constraints to fully lock the profile.

<img width="660" height="522" alt="Screenshot 2026-10-11 172836" src="https://github.com/user-attachments/assets/eab74fec-f7db-4bd7-823a-4087be2a299d" />

## Step 2: Extruding the Main Fork Body
- Select Finish Sketch to exit the two-dimensional sketching environment.
- Choose the Extrude command from the Solid toolbar and select the closed U-shaped profile.
- Set the direction to Symmetric and enter a total extrusion distance of 32 mm to form the solid fork block.
- Confirm the operation to generate the base three-dimensional body
<img width="452" height="487" alt="Screenshot 2026-10-11 173044" src="https://github.com/user-attachments/assets/c50b4918-d00d-4657-b7d9-291b68d6c1ef" />


## Step 3: Shaping the Rounded Eye-Ends and Pin Hole 

- Select Create Sketch and click on the outer flat side face of one of the fork prongs.
- Select the Circle tool and draw an outer circle of diameter 32 mm (radius R16) centered 36 mm away from the rear shoulder of the fork block.
- Draw a second concentric circle at the exact same center point with a diameter of 16 mm for the pin hole.
- Use the Line tool to connect the outer edges of the prong corners so the excess corner material forms closed regions outside the R16 curve.
- Select Finish Sketch and activate the Extrude command.
- Select the excess outer corner profiles and the inner 16 mm circular profile, set the operation to Cut, set the extent to All, and confirm to shape both rounded fork ends and drill the through-hole simultaneously.
<img width="552" height="617" alt="Screenshot 2026-10-11 173106" src="https://github.com/user-attachments/assets/fde9a2e1-d802-4cdf-823e-d41b98fc61fc" />

## Step 4: Constructing the Cylindrical Shaft
- Select Create Sketch and choose the flat rear vertical face (40 mm × 32 mm) of the fork body.
- Locate the center point of the rear face using construction lines or midpoint constraints.
- Select the Circle tool and draw a circle with a diameter of 18 mm at the center.
- Select Finish Sketch and choose the Extrude command.
- Select the 18 mm circular profile, set the operation to Join, and extrude outward by a distance of 32 mm to create the cylindrical stem.
<img width="740" height="277" alt="Screenshot 2026-10-11 173307" src="https://github.com/user-attachments/assets/fe6991b3-dae9-4e23-8884-82930dec1fbe" />

## Step 5: Generating the 2D Orthographic Drawing

- Save the completed 3D Fork End model in the project folder.
- Switch from the Design workspace to the Drawing workspace (From Design) and select an ISO standard drawing sheet.
- Place the Base View showing the main U-shaped fork profile, and enable Hidden Edges so internal features appear as dashed lines.
- Use the Projected View tool to generate the Top/Front view below and the Side view to the right of the base view.
- Add Center Marks and Centerlines to all circular arcs, pin holes, and cylindrical shaft axes.
- Use the Dimension tool to apply all required linear distances (52 mm, 40 mm, 36 mm, 32 mm, 18 mm, 11 mm), radius (R16), and diameters (Ø16, Ø18) matching the reference drawing.
- Update the title block details  and save the final drawing.
<img width="487" height="505" alt="Screenshot 2026-10-11 173330" src="https://github.com/user-attachments/assets/b0ac9edf-1572-44f1-8b6c-9e9fbc47433e" />


## OUTPUT:
<img width="1157" height="792" alt="Screenshot 2026-12-05 232627" src="https://github.com/user-attachments/assets/e61dd77c-58fc-48c2-920a-07e092a226db" />

ROSHINII MADHUBALA S

26007010

## RESULT
The 3D solid model and 2D orthographic engineering drawing of the Fork End component were successfully designed and dimensioned in Autodesk Fusion using sketching tools, geometric constraints, and solid modeling features.

