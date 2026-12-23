# AFV-08 · Is the code wrong, or is the test wrong?

Eldar Pangani, Ai-Factory.labs · 23 December 2026 · [Read the study](https://ai-factory-labs.com/research/afv-08.html)

Two AI reviewers pointed to the implementation in [SymPy #27741](https://github.com/sympy/sympy/pull/27741). The next commit edited a test. The original assertion was back at the branch tip and passed. That single disagreement is the reason we call the score agreement with the next edit.

## Check the scores offline

[Download the scoring kit](./AFV-08-Replay.zip). Open the extracted AFV-08 folder and run `python3 verify.py` with Python 3.12. Only the standard library is needed. The script checks file hashes, derives the changed side from each path and recalculates the scores from cases.json. It also checks the original scoring rule and the restoration results. It does not run models or rebuild historical repositories. This reduced dataset excludes raw logs, private tooling and third-party code.

## Who saw what

We screened 297 observations from 133 pull requests. We found 21 repeatable failures and selected the first 20 distinct pull requests, 17 from SymPy and three from pytest. The selection used later history. The two reviewers received the same excerpts from the earlier test, failure and available implementation changes. We withheld PR numbers, later patches and outcomes. The reviewers shared an environment and could have seen public code before.

## Reading cases.json

Each ID denotes one PR. The commit fields before, after and tip identify the failure, the next commit and the recorded branch tip. The path is the single changed file between before and after. For these 20 pairs the test paths contain /tests/ or start with testing/. Other paths here are implementation files. We checked each pair against GitHub. This rule is specific to the sample.

Both before runs failed. Each after and tip record contains two runs. A run qualifies if the outer process exited with zero, all original failing test names have a PASSED line in the final summary and that summary has no excluded skip, expected failure, unexpected pass or error count. We require all four qualifying runs. We did not map renamed tests. For F14, reading the entire log counted output from a nested run. Restricting the check to the final summary changed eligibility from 12 to 13. Neither prediction changed.

A and B are the saved labels. Only matching code or test labels count as a joint recommendation. The reviewers agreed on 17 of 20 cases. Six recommendations could not be scored. Of 13 eligible cases, ten matched the first edit, one differed and two had no joint call. A matched 10 of 12 calls and B matched 12 of 13. Always choosing tests would match eight of 13 and always choosing code would match five.

The restored records come from placing the whole earlier test module on the tip. The failed_again flag checks whether the original failing test names were among the failures. Eight passed twice and 12 failed twice. A repeated failure can have another cause. Restoration never changes the main score.

## Inspect F16

Compare test_odd_query in the [original file](https://github.com/sympy/sympy/blob/8f6bcc9e56096fc6eb11ae66d2380953c13daa6e/sympy/assumptions/tests/test_query.py), the [next commit](https://github.com/sympy/sympy/commit/a82e565e3cbd37cc7b4619e16789ff958f4b3608) and the [branch tip](https://github.com/sympy/sympy/blob/1cf088b420e0488e1e0a3d7a72cad2d293802309/sympy/assumptions/tests/test_query.py). The function was identical at the first and last snapshots. The middle version accepted None instead of True for the odd power query.

We cannot infer root cause, product accuracy or time saved from these observations. This is a retrospective, selected sample with locally recorded results.
