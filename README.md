# ForestOOB.jl

Out-of-bag error and variable importance for random forests.

Breiman's Forest-RI with its out-of-bag error, the error of its single trees, and permutation importance, tested on his published errors for 19 data sets and on the forests grown on the inputs his importance picked out.

Article: Breiman, L. (2001). Random Forests. Machine Learning 45(1), 5-32. [doi:10.1023/A:1010933404324](https://doi.org/10.1023/A:1010933404324)

## Usage

```julia
using ForestOOB, CSV, Tables, Random
d = Tables.columntable(CSV.File(download("https://raw.githubusercontent.com/Trumpingtons/PollisDatasets.jl/main/data/pima.csv")))
X = Float64.(hcat(d.pregnant, d.glucose, d.pressure, d.triceps, d.insulin, d.mass, d.pedigree, d.age))
y = ifelse.(d.diabetes .== "pos", 2, 1)
trees, oob, onetree = forest(X, y, 2, 1, 500, Xoshiro(1))  # the out-of-bag error of the forest and of its single trees
importance(X, y, 2, 1, 500, Xoshiro(1))  # % increase in the out-of-bag error when each input is permuted
```

## Vignette

[Out-of-bag error and variable importance for random forests](vignette/ForestOOB.tex), its LaTeX source: Pollis compiles it in Help > Documentation > Package Vignettes.

## License

MIT (see [LICENSE](LICENSE)).

## Tests

The tests compute the published tables below from their data and check every printed value, rounded to the digits printed:

- Breiman (2001), Figures 4 and 6, pp. 20-21: the most important input (`test/data/targets/figures.csv`)
- Breiman (2001), Section 10, pp. 20-21: forests on the chosen inputs, 100 runs of a 10% test set (`test/data/targets/section10.csv`)
- Breiman (2001), Table 2, p. 11: one run on the given test set (`test/data/targets/table2large.csv`)
- Breiman (2001), Table 2, p. 11: 50 runs of 300 training and 3,000 test cases (`test/data/targets/table2simulated.csv`)
- Breiman (2001), Table 2, p. 11: 100 runs of a 10% test set (`test/data/targets/table2small.csv`)

The data, downloaded from its links when the tests run or kept in `test/data/inputs`:

- `breastwisconsin`: <https://raw.githubusercontent.com/Trumpingtons/PollisDatasets.jl/main/data/breastwisconsin.csv>, PollisDatasets
- `ecoli`: <https://raw.githubusercontent.com/Trumpingtons/PollisDatasets.jl/main/data/ecoli.csv>, PollisDatasets
- `germancredit`: <https://raw.githubusercontent.com/Trumpingtons/PollisDatasets.jl/main/data/germancredit.csv>, PollisDatasets
- `glass`: <https://raw.githubusercontent.com/Trumpingtons/PollisDatasets.jl/main/data/glass.csv>, PollisDatasets
- `image`: <https://raw.githubusercontent.com/Trumpingtons/PollisDatasets.jl/main/data/image.csv>, PollisDatasets
- `ionosphere`: <https://raw.githubusercontent.com/Trumpingtons/PollisDatasets.jl/main/data/ionosphere.csv>, PollisDatasets
- `letters`: <https://raw.githubusercontent.com/Trumpingtons/PollisDatasets.jl/main/data/letters.csv>, PollisDatasets
- `liver`: <https://raw.githubusercontent.com/Trumpingtons/PollisDatasets.jl/main/data/liver.csv>, PollisDatasets
- `pima`: <https://raw.githubusercontent.com/Trumpingtons/PollisDatasets.jl/main/data/pima.csv>, PollisDatasets
- `satimage`: <https://raw.githubusercontent.com/Trumpingtons/PollisDatasets.jl/main/data/satimage.csv>, PollisDatasets
- `sonar`: <https://raw.githubusercontent.com/Trumpingtons/PollisDatasets.jl/main/data/sonar.csv>, PollisDatasets
- `vehicle`: <https://raw.githubusercontent.com/Trumpingtons/PollisDatasets.jl/main/data/vehicle.csv>, PollisDatasets
- `votes`: <https://raw.githubusercontent.com/Trumpingtons/PollisDatasets.jl/main/data/votes.csv>, PollisDatasets
- `vowel`: <https://raw.githubusercontent.com/Trumpingtons/PollisDatasets.jl/main/data/vowel.csv>, PollisDatasets
- `ziptest`: <https://hastie.su.domains/ElemStatLearn/datasets/zip.test.gz>, The zip-code digits, test set, from the same site
- `ziptrain`: <https://hastie.su.domains/ElemStatLearn/datasets/zip.train.gz>, The zip-code digits, training set, from the site of Hastie, Tibshirani and Friedman's The Elements of Statistical Learning

Run them with `using Pkg; Pkg.test("ForestOOB")`.

Made with [Pollis](https://pollis.org).
