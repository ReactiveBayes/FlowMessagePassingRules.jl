# Changelog

All notable changes to FlowMessagePassingRules.jl are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.1] - 2026-12-07

### Fixed

- The marginals test checks the distribution of the product of `m_in` and the message towards
  `in`, and accepts any multivariate normal form of it. Since ExponentialFamily 2.9.2 the product
  of two `MvNormalMeanCovariance` is returned in mean-covariance form, and the test, which asserted
  `MvNormalWeightedMeanPrecision`, failed on the latest dependencies. The rules are unchanged
  ([#2](https://github.com/ReactiveBayes/FlowMessagePassingRules.jl/pull/2)).

## [1.0.0] - 2026-10-12

The first release: the Flow node, an invertible transformation, with its flow models and layers, developed in the
[ReactiveMP](https://github.com/ReactiveBayes/ReactiveMP.jl) repository, whose history this
repository keeps.

[Unreleased]: https://github.com/ReactiveBayes/FlowMessagePassingRules.jl/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/ReactiveBayes/FlowMessagePassingRules.jl/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/ReactiveBayes/FlowMessagePassingRules.jl/releases/tag/v1.0.0
