Abaqus + Marmot + Cubit + Paraview
==================================

This project is a simple implementation of the workflow
- Cubit 
- Abaqus + Marmot
- Post-processing with Paraview using the `.fil` file throught Ensight Gold `.case` files

## Requirements

- Abaqus/Standard with compiled `Marmot` user subroutines
- Cubit
- Paraview
- AbaqusFil-FileTranslator from (github)[https://github.com/matthiasneuner/AbaqusFilFile-Translator]

## Workflow

The general workflow is as follows:
1. Create a mesh in Cubit. This pretty much the normal workflow you would do in Cubit. 
    - Create a 3D geometry
    - Mesh the geometry
    - Export the mesh to a `.inp` file in Abaqus format.
2. Adapt the mesh `.inp` file to change element types to the real ones, including the `UXXXX` user element identifiers for those elements which should be user elements.
3. Define your Abaqus simulation:
    - In the Abaqus `.inp` file, include the mesh file.
    - Before the mesh `.inp` inclusion, you have to define the user elemet using the `*USER ELEMENT` keyword.
    - Define the user element properties using the `*UEL PROPERTY` keyword. Please consider that the user element properties are defined with exactly 8 per line. Furthermore, first come the floating point properties, then the integer properties.
    - Define the output to the `.fil` file using the `*NODE FILE` and `*EL FILE` keywords. These resuls are not going to the `.odb` file, but to the `.fil` file. Reason is, that the `.odb` file cannot hold the user element `SDV` results, and, more importantly, Abaqus cannot visualize the user elements. Hence, we are using Paraview to visualize the results.
4. Run the simulation using the `abaqus job=job_name ...` command.
5. Post-process the results using Paraview. 
    - Convert the `.fil` file to a `.case` file using the `AbaqusFil-FileTranslator` tool.
    - This requires an export definition file, which is a simple text file that defines the export settings.
    - Open the `.case` file in Paraview.

