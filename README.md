# Learning Missing Dynamics in Epidemic Models

Course project applying the Universal Physics-Informed Neural Network 
(UPINN) approach of Podina et al.\ [1] to a SIRD epidemic model in
which the transmission term has been deliberately removed. A pair of
stacked neural networks is trained jointly to recover both the SIRD
trajectory and the hidden transmission term, and PySINDy is then used
to extract the learned term in symbolic form.

The full write-up is in [`UPINN_project.pdf`](UPINN_project.pdf).

## Main result

Given clean synthetic SIRD data, the method recovers

$$G_1 = G_2 = 0.190\, s \cdot i \qquad (\text{true: } \alpha\, s \cdot i,\ \alpha = 0.191),$$

i.e.\ both the correct functional form and the coefficient $\hat{\alpha} = 0.190$ — within $\sim 0.5\%$ of the true $\alpha$.

## Files

| File / folder | Contents |
|---|---|
| `UPINN_sird.ipynb` | Main notebook: SIRD data generation, UPINN training, PySINDy recovery. |
| `UPINN_project.pdf` | Project report (one-page poster format). |
| `sird.pth` | Trained model weights for the final run. Loadable in the notebook to skip retraining. |
| `G_pred.png`, `X_pred.png` | Figures used in the report. |
| `environment.yml` | Conda environment specification. |
| `DINN_workbook.ipynb` | Earlier exploratory notebook on Disease-Informed Neural Networks (DINNs); not part of the main result. |
| `UPINN_material/` | Reference material from the course: example UPINN implementation on Lotka–Volterra by Allan P. Engsig-Karup. |
| `litterature/` | PDFs of the papers cited in the report. |

## Running the code

Set up the environment with conda:

```bash
conda env create -f environment.yml
conda activate <env-name>
```

Then open `UPINN_sird.ipynb` and run cells top-to-bottom. To skip the
$10^5$-epoch training and load the pre-trained model instead, set
`train = 0` in the relevant cell.

## A note on reproducibility

Training is sensitive to the random seed — different initialisations
can lead to qualitatively different learned $G$-functions, even when
the final loss is similar (see Discussion in the report). The seed in
the notebook is one that produces a clean recovery; other seeds may
not.

## Acknowledgements and sources

The UPINN implementation in this project follows the stacked-network
example by **Allan P. Engsig-Karup** from the course
[SciML](https://github.com/apengsigkarup/SciML), included under
`UPINN_material/`.

The DINN workbook draws from the code accompanying Shaier et al.\
[2] ([github.com/Shaier/DINN](https://github.com/Shaier/DINN)).

## References

[1] Podina, L., Eastman, B., Kohandel, M. *Universal Physics-Informed
Neural Networks: Symbolic Differential Operator Discovery with Sparse
Data.* ICML 2023.

[2] Shaier, S., Raissi, M., Seshaiyer, P. *Data-driven approaches for
predicting spread of infectious diseases through DINNs: Disease
Informed Neural Networks.* Letters in Biomathematics, 8(1), 2022.

Full reference list in the [report](UPINN_project.pdf).
