Rectangular nodes are subcommands of the program `polatory`.

```mermaid
flowchart TD
    points[/Points/]
    filtered-points[/Filtered points/]
    interpolant[/"Interpolant (3D)"/]
    interpolant-2d[/"Interpolant (2D)"/]
    model[/"Model (3D)"/]
    model-2d[/"Model (2D)"/]
    points-normals[/Points with normals/]
    sdf-data[/SDF data/]
    surface[/"Surface (3D)"/]
    surface-25d[/"Surface (2.5D)"/]

    create-model[<code>create-model --dim 3</code>]
    create-model-2d[<code>create-model --dim 2</code>]
    estimate-normals[<code>estimate-normals</code>]
    fit[<code>fit --dim 3</code>]
    fit-2d[<code>fit --dim 2</code>]
    isosurf[<code>isosurface</code>]
    normals-to-sdf[<code>normals-to-sdf</code>]
    surf-25d[<code>surface-25d</code>]
    unique[<code>unique --dim 3</code>]

    subgraph "Data preparation"
    points --> unique
    unique --> filtered-points
    end

    subgraph "3D workflow"
    filtered-points --> estimate-normals
    estimate-normals --> points-normals
    points-normals --> normals-to-sdf
    normals-to-sdf --> sdf-data
    sdf-data --> fit
    create-model --> model
    model --(optional)--> fit
    fit --> interpolant
    interpolant --> isosurf
    isosurf --> surface
    end

    subgraph "2.5D workflow"
    filtered-points --> fit-2d
    create-model-2d --> model-2d
    model-2d --(optional)--> fit-2d
    fit-2d --> interpolant-2d
    interpolant-2d --> surf-25d
    surf-25d --> surface-25d
    end
```
