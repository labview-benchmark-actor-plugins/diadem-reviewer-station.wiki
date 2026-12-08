# diadem-reviewer-station — Test Plan (part 3 of 7)

| ID | Requirement | Level | Approach |
| --- | --- | --- | --- |
| [[T-020]] | [[DRS-REQ-020]] | Unit | Convert synthetic snapshots with one repository per normalized status and per level L0 to L4, one `UNKNOWN` and one `local` scope; read `requirements.tdms` back and assert each property, channel and label; assert that a wrong schema name and a malformed file are refused before any write, a station root inside an LBA run folder is refused, and that nothing is written outside `<stationRoot>`. |
| [[T-021]] | [[DRS-REQ-021]] | Windows unit, and laptop | On the laptop, build the Ecosystem Review sheet from a converted actual ecosystem snapshot; check the table, including the `alw-judge` conclusion beside the level for a repository with a run and `none` for one without, if both occur. In **Repositories**, select a cell and choose **Show details for &lt;repository&gt;** from its context menu; choose a different row the same way, then return to the first. Check that the heading, requirements and API elements match only the named repository each time. Check the scope, build time and `heuristic` for every level below L4. Record verdicts and unavailable cases, never invented rows. The host-free Windows test exercises the menu handlers, not native event delivery. |
| [[T-022]] | [[DRS-REQ-022]] | Unit, and laptop | With DIAdem stubbed, run `tools/open-requirements.ps1 -Snapshot -StationRoot` for each cause of criterion 2 and assert its exit code, its one line and an unchanged snapshot file (`test/open-requirements.test.mjs`); on the laptop, open a converted actual ecosystem snapshot and assert exit 0 after DIAdem reports the sheet built. |

---

Generated from [docs/testing/test-plan.md](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/blob/develop/docs/testing/test-plan.md) on `develop`. Edit the source in the repository, not this page.

