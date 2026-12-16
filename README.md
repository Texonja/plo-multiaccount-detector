# PLO Multiaccount Detector 0.9.1

A desktop tool that compares how Pot-Limit Omaha (PLO) accounts play in Hold'em Manager 2 hand histories. It ranks similar accounts for manual review.

## Results

- The bundled iPoker sample contains **150000 parsed hands** and **2713 players** represented in the statistics. All player names in the bundled sample are fictional replacements.
- The test split each account's hands into an earlier and a later half. The other half of the same account ranked first by score **16.3%** of the time. Of the first 100 pairs in the test report, **60.0%** matched two halves of the same account.
- A repeat run with the bundled backup and the same configuration produced a byte-for-byte match with the published candidates CSV.
- Reconstructed bets matched iPoker's recorded totals for **99.98%** of the player records in the sample hands.

The default score cutoff of **28** tied for the best precision in the top 500 and had the highest precision in the top 1000 across the tested cutoffs.

## Limitations

- Earlier and later hands from the same account serve as a proxy for real multi-account cases.
- Both threshold tuning and validation used the same sample.
- Scores flag leads for manual review. Shared ownership requires independent evidence.

## Run on Windows

1. Extract the Windows ZIP. Open **PLO-Detector-0.9.1** and double-click **PLO-Detector.exe**. The bundled sample report opens automatically. [Windows release](https://github.com/Texonja/plo-multiaccount-detector/releases/tag/v0.9.1)
2. To analyze your own hands, select **Open hand histories** and choose your iPoker archive folder. The tool reads XML files in that folder and its subfolders.
3. Select a pair in the report to compare its playing statistics. Open **Scoring** to see how each statistic affected the score.

| Ribbon action | What it does |
| --- | --- |
| Open backup | Analyze an HM2 `.pghembk` backup or SQL dump. |
| Open hand histories | Choose an iPoker archive folder, such as `HM2Archive\IPoker\2025\01`. Reads Omaha PL hands from XML files in that folder and its subfolders. Each game ID counts once. |
| Analyze | Rebuild the report from the current backup or hand-history folder using `config.json`. |
| Open report | Open a candidate CSV. Older likelihood scores are converted to the current scale on display and export. Keep the original `summary.json` alongside it for database totals. |
| Export CSV | Save visible pairs in the current order with all report columns. |

Click a heading to sort. Press **Ctrl+F** to find a player and **Esc** to clear the search. New reports go to `reports/`.

## Read a result

Suppose two accounts have **Score 81**, **Mutual rank 1** and **12 shared hands**. They are each other's closest match by score and played together in 12 recorded hands. The report lists them above a pair with **Score 92** and **Mutual rank 3** because it sorts by mutual rank first. Shared hands are evidence of overlap in the archive. Review the actual hands before drawing a conclusion.

## Run from source

Use Python 3.10+ with Tkinter. In the project directory install the runtime dependency, then double-click **OPEN_DETECTOR.bat**.

```powershell
python -m pip install -r requirements.txt
```

**RUN_MULTIACCOUNT_REPORT.bat** runs the batch workflow. In PowerShell the equivalent CLI invocation is:

```powershell
$env:PYTHONPATH = "src"
python -m plo_multiaccount_detector --input database.pghembk --out reports/my_run
```

For a hand-history folder, use `python -m plo_multiaccount_detector --input "I:\HM2Archive\IPoker\2025\01" --out reports/january`.

Add `--no-validate` to skip the self-test. See the methodology for test and build commands.

## Further reading

- [Methodology](docs/METHODOLOGY.md)
- [Sample shortlist](sample_output/top_candidates.md)
- [Full validation and individual ranks](sample_output/validation.json)

![Main window](docs/screenshots/main.png)

## License
MIT, see [LICENSE](LICENSE).
