# Optimal Replicable Mean Testing under a Covariance Bound

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/optimal-replicable-mean-testing-under-a-covariance-bound.html) | [DOI](https://doi.org/10.5281/zenodo.25741257)

How many samples suffice to test the norm of a heavy-tailed mean while protecting individual records and repeating the same decision on fresh data?

A polynomial-time test separates two norm thresholds under a covariance upper bound. The sample complexity depends on the Frobenius and operator norms of that bound, allowing very different noise levels in different directions. A shared random threshold ensures agreement even on input laws outside the testing promises, while independent noise protects each record conditional on the public seed. At constant error the required group count under pure privacy scales as max{1/ρ², 1/(ερ)}, where ρ is the disagreement allowance and ε the privacy parameter. The analysis also treats approximate privacy and accuracy under adversarial replacements.

Keywords: replicability, mean testing, bounded covariance, differential privacy, anisotropic noise, robust statistics
