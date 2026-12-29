# hypothesis-crosshair

[![Downloads](https://pepy.tech/badge/hypothesis-crosshair)](https://pepy.tech/project/hypothesis-crosshair)


Add the power of solver-based symbolic execution to your
[Hypothesis](https://hypothesis.readthedocs.io/en/latest/index.html)
tests with
[CrossHair](https://github.com/pschanely/CrossHair).

Just 
```
pip install hypothesis-crosshair
```

and then add a backend="crosshair" setting, like so:

```python
from hypothesis import given, settings, strategies as st

@settings(backend="crosshair")
@given(st.integers())
def test_needs_solver(x):
    assert x != 123456789
```


Docs hopefully coming soon. In the meantime, start a
[discussion](https://github.com/pschanely/hypothesis-crosshair/discussions)
or file an [issue](https://github.com/pschanely/hypothesis-crosshair/issues).


## FAQ

### Can I try using crosshair for ALL my hypothesis tests?

Yes! Create or edit your pytest
[conftest.py](https://docs.pytest.org/en/7.1.x/reference/fixtures.html#conftest-py-sharing-fixtures-across-multiple-files)
file to register a profile like the following:

```python
from hypothesis import settings

settings.register_profile(
    "crosshair",
    backend="crosshair",
)
```

And then run pytest using the profile you've defined:
```
pytest . --hypothesis-profile=crosshair 
```


## Changelog

### Next Version
* Require `crosshair-tool>=0.0.119`.
* Warm-started (corpus-seeded) iterations replay their seed inputs more
  faithfully: draws that have a seed value are no longer realized before the
  seed value is applied, and realization prefers the seed value.
* Give every test case the same time budget for realizing its values afterward.
  Previously, only the first test case in a run had its timeouts extended for
  realization. This matters with CrossHair releases that enforce the path
  timeout during realization.

### 0.0.34
* Fix spurious test failures caused by values that your strategy cannot produce.
  For example, `st.floats().filter(partial(operator.le, 0))` could produce
  `nan`, and passing an `st.datetimes()` value to C code (such as pydantic's
  validators) could raise an `IndexError` inside Hypothesis. These sometimes
  surfaced as a `FlakyBackendFailure`.

### 0.0.33
* Support CrossHair 0.0.114 and later, and require it (`crosshair-tool>=0.0.114`).
  Without this update, most tests will fail with nondeterminism errors under
  newer CrossHair releases.
* Drop support for Python 3.9, and add support for Python 3.15.

### 0.0.32
* Follow the probability `p` that Hypothesis passes to `draw_boolean`, instead
  of CrossHair's default (which favors `False`). Collections drawn by CrossHair
  are no longer biased toward being short.

### 0.0.31
* Set `HYPOTHESIS_CROSSHAIR_MAX_UNINTERESTING_ITERATIONS` to stop symbolic
  exploration once that many consecutive iterations have reached no new code
  locations. Hypothesis then runs its remaining examples (up to `max_examples`)
  with its normal random generation, so this does not bound total test time.
  Unset by default.

### 0.0.30
* Avoid a spurious InvalidArgument error from hypothesis when CrossHair
  is generating imprecise symbolic floats. See details in
  [this issue](https://github.com/pschanely/CrossHair/issues/491).

### 0.0.29
* Fix a mismatch in time units used by CrossHair >= 0.0.106 and the plugin.
  Re-aligned and set minimum CrossHair version to 0.0.106.

### 0.0.28
* Implement the `replay_choices` provider hook, letting Hypothesis warm-start
  CrossHair with high-coverage choice sequences (for example, a corpus found
  by [HypoFuzz](https://hypofuzz.com/)). Each enqueued sequence is handed to
  CrossHair's new `smt_for_unification` API, biasing the solver so
  that user-code branches taken under the seed are recorded in the search
  tree; follow-up (unseeded) iterations then explore the sibling branches
  the seed left unvisited. 
  (fixes [#26](https://github.com/pschanely/hypothesis-crosshair/issues/26))

### 0.0.27
* Prevent a NotDeterministic exception from escaping during post-test-run realization.

### 0.0.26
* Ensure CrossHair respects the no-characters-allowed constraint (`st.characters(alphabet="")`).
  This strategy should now produce only the empty string. (previously CrossHair would
  allow it to produce any string)

### 0.0.25
* Prevent internal crosshair errors from getting exposed while trying to 
  recover from a user-level exception.
* Synchronize with recent hypothesis API updates.
  (fixes [#40](https://github.com/pschanely/hypothesis-crosshair/issues/40)
  and [#42](https://github.com/pschanely/hypothesis-crosshair/issues/42))

### 0.0.24
* Do not attempt to capture and retry hypothesis internal exceptions.
  (fixes [#34](https://github.com/pschanely/hypothesis-crosshair/issues/34))

### 0.0.23
* Prevent an incorrect verified claim under SMT-heavy analysis.
  (fixes [pschanely/CrossHair#354](https://github.com/pschanely/CrossHair/issues/354))

### 0.0.22
* Abort concrete executions with invalid draws.
  (fixes [#29](https://github.com/pschanely/hypothesis-crosshair/issues/29))
* Adjust how the preventative measures in v0.0.21 work for recursive datastructures.

### 0.0.21
* Avoid occasional unexpected errors when stopping a test run with Ctrl-C.
* Prevent over-expansion when generating recursive datastructures. (fixes [#27](https://github.com/pschanely/hypothesis-crosshair/issues/27))

### 0.0.20
* Avoid potential import warning when registering ourself with hypothesis.
* Skip constraint checking when performing a concrete re-execution.

### 0.0.19
* Limit the re-thow behavior in 0.0.17 to Unsatisfiable errors exclusively
* Change default path timeout to 2.5 seconds
* Prevent false positives by ensuring user exceptions are only exposed under concrete executions.

### 0.0.18
* Ensure drawn floats respect hypothesis signed-zero semantics for min_value/max_value.

### 0.0.17
* Do not interpret Unsatisfiable errors as user exceptions; just re-throw, so that hypothesis can act appropriately.
* Report CrossHair path abortions to hypothesis as `discard_test_case` instead of `verified`.
  This lets Hypothesis report unsatisfiable strategies correctly when run under crosshair.

### 0.0.16
* Integrate hypothesis's new BackCannotProceed exception, which will reduce the likelihood of FlakeyReplay errors.
* Validate suspected counterexamples with concrete executions.
* Treat nondeterminism as an unexplored path rather than a user error. (though we might change this back later)
* Ensure realization logic called by hypothesis cannot grow the path tree.
* Allow for collapsing more SMT expressions when drawing strings and floats.

### 0.0.15
* (was never released)

### 0.0.14
* Support the revised hypothesis provider draw interfaces as of hypothesis `v6.112.0`.

### 0.0.13
* Integrate with the hypothesis [observability system](https://hypothesis.readthedocs.io/en/latest/observability.html).

### 0.0.12
* Error early when trying to nest hypothesis tests. (which will otherwise put CrossHair into a bad state)

### 0.0.11
* Address errors when the solver can't keep up (fixes [#20](https://github.com/pschanely/hypothesis-crosshair/issues/20))

### 0.0.10
* Reduce the numebr of iterations required to generate valid datetimes

### 0.0.9
* Quietly ignore iterations that appear to be failing due to symbolic intolerance.
