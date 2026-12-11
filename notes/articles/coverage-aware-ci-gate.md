# Gate an assessment on evidence coverage

Keep the score for diagnosis. Require complete coverage and citations before applying a score threshold to decide whether to pass the assessment. In the [frozen Hermes Labs report](https://github.com/hermes-labs-ai/hermes-rubric/blob/eefee5413d2c6749763c5f70ba7848e5ee30db70/examples/junit/examples/partial.md), the evaluator saw the first 29 of 77 bytes of a synthetic dispatch note. The example policy holds its 9.0/10.0 assessment at a threshold of 8.

## Replay the decision

Open `examples/junit/` in the [pinned source checkout](https://github.com/hermes-labs-ai/hermes-rubric/tree/eefee5413d2c6749763c5f70ba7848e5ee30db70/examples/junit). Use Python 3.10 or later. The exporter reads the frozen JSON and uses the standard library, so the replay needs no packages, network, or model call.

```sh
report_dir=$(mktemp -d)
for case in complete below partial; do
  if python3 export_junit.py --minimum-score 8 \
    --output "$report_dir/$case.xml" "$case=fixtures/$case.json"; then
    status=0
  else
    status=$?
  fi
  printf '%s exit=%s\n' "$case" "$status"
done
cat "$report_dir"/*.xml
```

| Frozen case | JUnit result | Exit |
| --- | --- | --- |
| `complete` | Pass | `0` |
| `below` | Failure | `1` |
| `partial` | Skipped with a hold reason | `1` |

This example uses `skipped` to make the hold visible in the report. Make CI propagate the actual process exit status. A dashboard that treats skipped tests as advisory can otherwise hide the hold. Keep the native assessment alongside JUnit when reviewers need to inspect coverage or citations. The fixture and scripted scores exercise the policy and report handling. [Exporter policy and controls](https://github.com/hermes-labs-ai/hermes-rubric/blob/eefee5413d2c6749763c5f70ba7848e5ee30db70/examples/junit/README.md)

## Use the same gate in GitHub Actions

After a trusted producer writes `artifacts/assessment.json`, add this step to a job with Bash and Python 3.10 or later. It evaluates the saved artifact and writes JUnit without model calls.

```yaml
- name: Gate the saved assessment
  uses: hermes-labs-ai/hermes-rubric/.github/actions/assessment-gate@87254a798a7fe7737b2094952509cfe7ad1cc716
  with:
    minimum-score: "8"
    report-path: ${{ runner.temp }}/assessment-junit.xml
    cases: release=artifacts/assessment.json
```

Keep the default step failure behavior in a real gate. If you upload the JUnit report, configure that upload to run after a failed gate. The [hosted consumer replay](https://github.com/roli-lpci/awesome-evals/actions/runs/48726137128) ran the pinned action from a separate repository against public synthetic inputs. It checked the step outcome and report for the complete, below-threshold, partial and missing-assessment cases. The replay continued after expected failures to make those assertions.
