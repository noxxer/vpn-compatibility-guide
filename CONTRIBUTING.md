# Add a VPN compatibility case

A report is useful if it helps the next reader choose a check or rule out an explanation. A failed workaround, a version where the symptom disappeared, or two VPNs working together without changes all qualify. Other VPN pairs and operating systems are welcome. **Use observations you already have.** Don't interrupt a working network to fill in a table.

## Share an observation without Git

Choose **Issues → New issue → Compatibility report**. For an outdated instruction or a factual error, choose **Correction or outdated guidance**. Summarize the symptom and evidence in your own words. See [what to keep private](SECURITY.md) before posting.

## Add a case by pull request

1. Search the [compatibility index](docs/compatibility.md) for your OS, clients and symptom. If you're confirming the same setup, append a dated observation to the existing case. Keep contradictory results and explain how the setups differ. Use a separate case for a different mechanism or a materially different setup.
2. Copy [the template](cases/TEMPLATE.md) to `cases/<os>/<client-a>-<client-b>-<symptom>.md`. Use lowercase names and hyphens, for example [the macOS route-binding case](cases/macos/tailscale-amneziawg-route-binding.md). Write the case in English. Replace all prompts, remove comments and add a link back to `../../docs/compatibility.md`.
3. Describe what each VPN was meant to carry, what failed, what still worked and the first safe check. Include versions and a date. If you changed something, describe the result, risks, rollback and anything else that changed. Label untested steps explicitly. A short counterexample beats a speculative fix.
4. Add one row under [Cases by platform and symptom](docs/compatibility.md#cases-by-platform-and-symptom). Link to the case, not to an external paste. Use the same evidence, outcome and date in both places. If you added an observation to an existing case, update its row only if the summary changed.
5. Open a PR titled `case: <client pair> on <OS> — <symptom>`. A new case normally changes only the case file and the index. No edits to either README or a global support claim are required. For documentation corrections, edit the affected page directly and link a primary source.

Example index row (replace the placeholders):

```text
| OS and version | [Client pair: symptom](../cases/os/client-a-client-b-symptom.md) | Partial: what worked, what didn't | Reported | YYYY-MM-DD |
```

## Evidence and outcome

New community cases start as **Reported**. This acknowledges a contributor's observation without implying that maintainers repeated it. **Observed** means the maintainers tested the specific result. Link public documentation as **Source** and label untested explanations **Hypothesis**. See [evidence levels](docs/compatibility.md#what-the-evidence-means).

| Outcome | Use when |
|---|---|
| Worked | All checks for the stated goal passed. Name that goal. |
| Partial | Some paths recovered, while others failed or remain untested. |
| Failed | The tested change did not restore the specified behavior. |
| Inconclusive | Evidence is missing or other changes prevent interpretation. |

## Before submitting

Check links in the rendered Markdown. Keep raw logs, addresses, screenshots, VPN profiles, packet captures and credentials out of the entire Git history, including filenames and commit messages. Use invented data for test fixtures. Never ask readers to disable protection or bypass a managed network. A reviewer can check the reasoning without reproducing a disruptive experiment.
