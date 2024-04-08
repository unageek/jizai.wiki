Rectangular nodes are subcommands of the program `polatory`.

```mermaid
flowchart TD
    data-cv[/"Data with CV prediction"/]
    data-pred[/"Data (prediction)"/]
    data[/Data/]
    emp-variog[/Empirical variogram/]
    eval-points[/Evaluation points/]
    filtered-data[/Filtered data/]
    interpolant[/Interpolant/]
    isosurface[/Isosurface/]
    model[/Model/]
    fitted-model[/Fitted model/]

    create-model[<code>create-model --dim d</code>]
    cv[<code>cross-validate --dim d</code>]
    eval[<code>evaluate --dim d</code>]
    fit-model[<code>fit-model-to-variogram --dim d</code>]
    fit[<code>fit --dim d</code>]
    isosurf[<code>isosurface</code>]
    show-model[<code>show-model --dim d</code>]
    show-variog[<code>show-variogram --dim d</code>]
    unique[<code>unique --dim d</code>]
    variogram[<code>variogram --dim d</code>]

    subgraph "Data preparation"
    data --> unique
    unique --> filtered-data
    end

    subgraph "Variogram calculation"
    filtered-data --> variogram
    variogram --> emp-variog
    emp-variog --> show-variog
    end

    subgraph "Model selection and evaluation"
    create-model --> model
    emp-variog --> fit-model
    model --> fit-model
    fit-model --> fitted-model
    filtered-data --> cv
    fitted-model --> cv
    cv --> data-cv
    fitted-model --> show-model
    end

    subgraph "Prediction"
    filtered-data --> fit
    fitted-model --> fit
    fit --> interpolant
    eval-points --> eval
    interpolant --> eval
    eval --> data-pred
    interpolant --3D-only--> isosurf
    isosurf --> isosurface
    end
```
