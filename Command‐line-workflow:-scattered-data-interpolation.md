Rectangular nodes are subcommands of the program `polatory`.


```mermaid
flowchart TD
    data[/Data/]
    eval-points[/Evaluation points/]
    filtered-data[/Filtered data/]
    filtered-grad-data[/Filtered gradient data/]
    grad-data[/"Gradient data (optional)"/]
    interpolant[/Interpolant/]
    interpolated-data[/"Interpolated data"/]
    isosurface[/Isosurface/]
    model[/Model/]

    create-model[<code>create-model --dim d</code>]
    eval[<code>evaluate --dim d</code>]
    fit[<code>fit --dim d</code>]
    isosurf[<code>isosurface</code>]
    unique[<code>unique --dim d</code>]
    unique-grad[<code>unique --dim d</code>]

    subgraph "Data preparation"
    data --> unique
    unique --> filtered-data
    grad-data --> unique-grad
    unique-grad --> filtered-grad-data
    end

    subgraph "Interpolation"
    filtered-data --> fit
    filtered-grad-data --> fit
    create-model --> model
    model --(optional)--> fit
    fit --> interpolant
    interpolant --> eval
    eval-points --> eval
    eval --> interpolated-data
    interpolant --3D-only--> isosurf
    isosurf --> isosurface
    end
```
