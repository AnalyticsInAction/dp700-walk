# Chapter 4 · Review and merge the correction

[Interactive player](Watch.html) · [Video](Chapter-4.mp4) · [Transcript](Transcript.md) · [Exam coverage](Coverage.md)

Would you approve a change that passes every test? Watch the first review before reading the solution below. For each question, jot down the problem, the objective, the constraints and the evidence you would accept.

## Find a step

| Time | Section |
|---|---|
| 00:00 | Review and merge the correction |
| 00:30 | Series roadmap |
| 00:40 | Preview the outcome |
| 00:54 | What did we prove? |
| 01:50 | Two versions of the notebook |
| 03:21 | Create a pull request |
| 05:26 | Read the Git diff |
| 06:54 | Practice 1 · Review the proposal |
| 07:18 | **Pause 1** · Review the proposal |
| 07:24 | Trace the data source |
| 08:29 | Leave a review comment |
| 09:03 | How policies protect main |
| 10:37 | Should we put the old IDs back? |
| 11:26 | Physical and logical identity |
| 12:36 | Choosing a configuration method |
| 13:31 | Configure Git binding |
| 14:15 | Inspect the follow-up commit |
| 16:05 | Test the binding in isolation |
| 18:01 | Close the review |
| 18:32 | What is a merge conflict? |
| 19:11 | Choose a merge strategy |
| 20:05 | Complete the merge |
| 21:03 | What changed in Fabric? |
| 21:39 | Practice 2 · Choose the next step |
| 22:09 | **Pause 2** · Choose the next step |
| 22:14 | Verify the integration |
| 23:09 | Check the runtime |
| 23:59 | Validate six trips |
| 25:11 | Troubleshoot the baseline |
| 26:04 | Knowledge recap |
| 26:24 | Original exam practice |
| 26:53 | **Exam pause** · Evaluate the branching constraints |
| 27:02 | Exam explanation |
| 27:27 | Next · Deployment pipelines |

## Inspect the recorded exercise

The three questions work offline. The links below open the private lab if you have access. The six trips are synthetic. Use commit links to inspect the recorded versions even after branch tips move.

| Evidence | What to look for |
|---|---|
| [Starting point on main](https://dev.azure.com/Analytics0221/DP700-Training/_git/DP700-Training/commit/d650952c76de10633008711f5f945aae4052353a) | Original definition and common ancestor |
| [Feature correction](https://dev.azure.com/Analytics0221/DP700-Training/_git/DP700-Training/commit/2d1799e9986c517e32cbc18bd8812403e0fb47ff) | Four replacements in fabric/Trailer_Baseline.Notebook/notebook-content.py |
| [Pull request 1](https://dev.azure.com/Analytics0221/DP700-Training/_git/DP700-Training/pullrequest/1) | Review the discussion, Updates, Commits and combined Files view. The training comment is a self-review. |
| [Binding revision 9ac69d1d](https://dev.azure.com/Analytics0221/DP700-Training/_git/DP700-Training/commit/9ac69d1d52133ebd48fc21990ac72af915754d81) | The source branch gained a second commit on the same request. Refresh the browser if Files still shows the first version. |
| [Binding Check](https://app.powerbi.com/groups/74b55e61-730a-430b-b4ae-3559eb10da20/list?experience=power-bi) | Separate trial workspace for checking an import without manually reattaching the lakehouse |
| [Squash commit 18344233](https://dev.azure.com/Analytics0221/DP700-Training/_git/DP700-Training/commit/183442334d8929bc718e0933aa170b75c72a4c37) | A single parent, d650952c. The source retains its two original commits. Check the actual history when interpreting the ahead and behind counts. |
| [Dev](https://app.powerbi.com/groups/72dd770c-1ce6-4ae8-8844-d5557afaa79b/list?experience=power-bi) and [Fix Trip B](https://app.powerbi.com/groups/1abc2487-e1b3-4ad4-b4ea-163e94745418/list?experience=power-bi) | Branch, /fabric folder, synced revision, notebook attachment and local lakehouse ID |
| [Historical results](https://app.powerbi.com/groups/72dd770c-1ce6-4ae8-8844-d5557afaa79b/lakehouses/fdb93828-114f-48a6-99fe-ac0659e51dda?experience=power-bi&selectedPath=dbo%2Ftrailer_ch1_baseline) | The saved Trip B still reads Yes / No / Review. |

## Rehearse the workflow independently

Use separate practice branches and workspaces for changes. You need Fabric capacity, permission to create workspaces and connect to Git, and the appropriate Azure Repos rights. Start with copies of the Chapter 1 inputs and notebook. Use your own test target branch with an original six-row baseline already in place. The player package contains no credentials or live data.

1. In **Repos → Branches**, identify the source tip, target tip and shared ancestor. In each connected workspace check **Source control → Changes** and **Updates**. Preserve unrelated edits. Inspect the target branch policies and check for an existing PR.
2. In **Repos → Pull requests**, create a draft from the correction branch into your practice target. Describe the exact-capacity case and attach test evidence. Leave automatic completion off. Link a real work item if one exists.
3. Inspect **Files**. At line 62, identify which operator includes equality. At lines 11, 13 and 16, match each object identifier to the actual item or workspace URL. Ask where `Files/trips.csv` resolves. The same three files in two workspaces can give the same results even if the binding is wrong.
4. Leave an inline comment describing the risk, requested change and evidence. Keep the thread active during the revision. A team's required reviewer can request changes with **Wait for author** and approve after checking the new version. Respect all existing policies.
5. Compare `fabric/TrailerLake.Lakehouse/.platform` on both branches. The recorded logical ID is `59e51dda-ac06-99fe-48a6-114ffdb93828`. In the source notebook verify the local pin, then use **Settings → Git settings → Git binding → Lakehouse in new workspace**. Leave unrelated resource settings alone. Commit only the reviewed changes from the source workspace. Let Fabric manage its settings files.
6. Use **Updates** for the latest push, **Commits** for the source history and **Files** for the whole proposal. Check the effective dependency against the logical ID. Investigate remaining physical pointers, absolute paths or unexpected code. Directly putting the old Dev IDs on the source branch would create an incoming update in Fix Trip B and risk redirecting it on sync.
7. Test a fresh import into an empty validation workspace using the same branch and folder, without manually fixing any attachment. Compare the synced revision and local runtime identifiers. There is no need to seed data to prove binding. If it points elsewhere, leave the request open and investigate.
8. Record the results and resolve the discussion. Publish the draft and obtain any required independent reviews. If either tip changes, review again. In a conflict, reconcile the intent of both edits on the source branch and repeat the tests.
9. For this exercise, **Squash commit** combines the complete correction into one target revision. The lab initially selected branch deletion and automatic work item completion. We cleared both before **Complete merge**. No reviewer vote was cast. Record the new target ID. The retained source history remains useful for training. Start new changes from updated main.
10. Inspect the whole incoming batch in the target workspace before **Update all**. Stop for unexpected changes, deletions, local work or conflicts. Update all began applying changes immediately in our lab. Verify the synced revision, notebook, lakehouse, original files and saved table. A deployment to Test is a separate operation.

## Verify the actual dependency before any file reads

**Already open in another tab?** Our older tab displayed a warning after the Git update. Use **View changes** to investigate any competing edits. Our five-cell comparison showed that **Your version** still had `>=`. **Saved version** contained the reviewed `>`. After checking that no unrelated edits would be lost, we selected **Keep this version** under **Saved version**. Compare your own versions before choosing. Confirm the revised comparison and the lakehouse pin before testing. Saving a stale definition could undo the change.

In our revised diff, `notebook-settings.json` contains `{"auto-binding":{"lakehouse":"on"}}`. The default and known lakehouse references in `notebook-content.py` both use the logical ID from the lakehouse's `.platform` file. Fabric generated all-zero workspace references, including a new line 17. The comparison moved from line 62 to 63. These are the observed changes in this export. Never type zeroes into a dependency field to imitate them.

In a fresh session, use a temporary check before the original notebook cells. Fill the three placeholders from the expected workspace, notebook and lakehouse URLs, independently of the runtime output. Use the identifiers after `groups/`, `synapsenotebooks/` and `lakehouses/`. This example assumes the notebook and lakehouse should be in the same workspace.

```python
workspace = "EXPECTED-WORKSPACE-ID"
notebook = "EXPECTED-NOTEBOOK-ID"
lakehouse = "EXPECTED-LAKEHOUSE-ID"
ctx = notebookutils.runtime.context
expected_ids = {
    "currentWorkspaceId": workspace,
    "currentNotebookId": notebook,
    "defaultLakehouseWorkspaceId": workspace,
    "defaultLakehouseId": lakehouse,
}
for field, expected_id in expected_ids.items():
    assert ctx[field] == expected_id, (field, ctx[field], expected_id)
    print(field, ctx[field])
```

Stop if any expected field is absent or wrong. Verify the pin, the owning workspace, the Git export and the session. Never commit the temporary checks or environment-specific test values.

Our import test used an empty trial workspace. The new notebook and its default lakehouse both resolved inside Binding Check. No trip files were needed to establish this.

| Recorded workspace | Workspace prefix | Notebook prefix | Physical lakehouse prefix |
|---|---|---|---|
| Dev | 72dd770c | 29da707b | fdb93828 |
| Fix Trip B | 1abc2487 | 6183f2d1 | ffc3d1a2 |
| Binding Check | 74b55e61 | 1696fc89 | f2b3e10c |

These prefixes help locate the items on screen. Compare the **full** identifiers in your checks.

## Compare with history without writing a table

Use this small in-memory example only in the six-trip practice target with its original table already present. The validation workspace does not need the historical table. First inspect the three original CSV files and read the saved rows.

```python
original_files = {
  "trips.csv": "trip_id,truck_name,litres_delivered,source_port\nA,Rimu,14000,Lyttelton\nB,Rimu,18000,Timaru\nC,Rimu,20000,Lyttelton\nD,Kauri,17000,Timaru\nE,Totara,19000,Lyttelton\nF,Kowhai,7000,Timaru\r\n",
  "trucks.csv": "truck_name,truck_capacity_l\nRimu,18000\nKauri,15000\nTotara,20000\r\n",
  "checklist.csv": "trip_id,trailer_attached\nA,No\nB,No\nC,Yes\nD,No\nE,Yes\nF,\r\n"
}
for filename, expected_text in original_files.items():
    assert notebookutils.fs.head('Files/' + filename, 1024) == expected_text, filename
print('PASS   All three CSVs match Chapter 1')

columns = ["trip_id", "litres_delivered", "truck_capacity_l",
           "inferred", "reported", "result"]
def rows(frame):
    return [tuple(r) for r in frame.select(*columns).orderBy("trip_id").collect()]

table_name = "dbo.trailer_ch1_baseline"
assert spark.catalog.tableExists(table_name)
before = rows(spark.table(table_name))
assert [r[0] for r in before] == list("ABCDEF")
assert before[1] == ("B", 18000, 18000, "Yes", "No", "Review")
```

Run the original cells **1–3 only** in the same session, then compare every row.

```python
from collections import Counter
after = rows(results)
assert [r[0] for r in after] == list("ABCDEF")
assert [r[0] for r in after if r[1] == r[2]] == ["B"]
expected = [('A',14000,18000,'No','No','Agree'), ('B',18000,18000,'No','No','Agree'),
            ('C',20000,18000,'Yes','Yes','Agree'), ('D',17000,15000,'Yes','No','Review'),
            ('E',19000,20000,'No','Yes','Review'), ('F',7000,None,'Unknown','Unknown','Missing')]
assert [r for r in before if r[0] != "B"] == [r for r in after if r[0] != "B"]
assert after == expected
assert after[5][-3:] == ("Unknown", "Unknown", "Missing")
assert Counter(r[-1] for r in before) == {"Agree": 2, "Review": 3, "Missing": 1}
assert Counter(r[-1] for r in after) == {"Agree": 3, "Review": 2, "Missing": 1}
assert rows(spark.table(table_name)) == before
print("PASS   Only B changed   |   All six rows checked   |   History intact")
```

Cell 4 can create the table if missing. With the original table present, its equality assertion should detect the correction. Cell 5 finds B at capacity in saved results regardless of the predicted answer. Keep the baseline intact. Remove only the temporary checks and verify the source control status.

## Recorded outcome in Dev

All four runtime identifiers matched. The three input files matched Chapter 1. Only B changed, from Yes / No / Review to No / No / Agree. The historical table retained its original six rows.

| Classification | Historical | Integrated |
|---|---|---|
| Agree | A, C | A, B, C |
| Review | B, D, E | D, E |
| Missing | F | F |

The integrated results were checked in memory. No deployment to Test took place. Before scheduling a future unattended run, separate the historical comparison from checks that should pass on the corrected calculation.

## Ask Codex

Use **Ask Codex** to pause and prepare an editable prompt. Copy it into chat if you want help. The player sends nothing automatically. Use **Back** to return, **Replay task** to try again or **Continue** to see the explanation.

Read more about [notebook Git settings](https://learn.microsoft.com/en-us/fabric/data-engineering/notebook-source-control-deployment), [dependency binding](https://learn.microsoft.com/en-us/fabric/cicd/cross-workspace-dependency-binding), [runtime context](https://learn.microsoft.com/en-us/fabric/data-engineering/notebookutils/notebookutils-runtime) and [merge choices](https://learn.microsoft.com/en-us/azure/devops/repos/git/complete-pull-requests?view=azure-devops).
