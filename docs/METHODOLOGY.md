# Methodology

## Hands used in the report

The default analysis reads iPoker Pot-Limit Omaha hands from a Hold'em Manager 2 backup, a SQL dump, or a folder of XML hand histories. The importer searches subfolders and skips duplicate game numbers from the same site. The report uses 5- and 6-handed play for its statistics and requires at least 50 hands per account by default. It counts shared hands across all observed table sizes.

## Scoring

For each statistic, the detector compares two models. One uses the same underlying frequency for both accounts. The other draws a frequency independently for each account from the player population.

The detector uses a grid of 400 possible frequencies from 0.0025 to 0.9975. It fits the weights to all profiles from the full run in 300 expectation-maximization steps. After each step it smooths the weights with a Gaussian kernel with a standard deviation of three grid steps. It then normalizes the weights. The grid can represent several common playing styles. The fitted weights are in `summary.json` under `grid_prior`.

| Stat | Successes / opportunities |
| --- | --- |
| VPIP | Hands with a voluntary preflop investment / hands dealt |
| PFR given VPIP | Hands raised preflop / hands with a voluntary investment |
| 3Bet | Hands with a first re-raise / hands with an opportunity to first re-raise |
| WTSD | Showdowns / flops seen |
| W$SD | Winning showdowns / showdowns |

The score is 10 times the sum of the base-10 log likelihood ratios for the enabled statistics. A contribution of +10 means the counts are ten times as likely under the shared-frequency model for that statistic. A negative contribution favors separate frequencies. A statistic contributes zero when either account has no opportunities.

Version 0.9.1 multiplies scores by 10. For example, a score of 8.94 in version 0.9 reads 89.4 on the current scale. Scores can exceed 100. The detector ranks pairs before rounding the scores to nine decimal places for CSV export. The CSV also records the unscaled total in `score_log10_lr` and the individual contributions in the `*_log10_lr` columns.

Conditioning PFR on VPIP reduces the overlap between the two measures. Correlation between other statistics and differences in opponents or stakes can still affect the total. Use the score as a measure of similarity. A conclusion about shared ownership requires independent evidence.

## Rank and filter pairs

The detector lists the 50 closest matches by score for each eligible account. **Mutual rank** is the higher number of the two ranks. For example, if A ranks B second and B ranks A fourth, the mutual rank is 4. With the default list length, a missing match receives rank 51. Set `neighbor_list_size` to change the list length. Ties within a list use the account name.

The default minimum score is 28. Set `min_score_points_to_report` in `config.json` to change it. The detector converts the older `min_score_to_report` setting automatically. It sorts qualifying pairs first by lowest mutual rank, then by highest score. It keeps up to 2,000 pairs. In the 150,000-hand sample, 4,793 pairs pass the cutoff and 2,000 appear in the report.

Shared hands and dates give context for manual review. The detector labels any account seated in more than half of the parsed hands **probable database owner** and applies the standard eligibility rules to it. The CSV includes the previous Beta score in `legacy_beta_score` on the same ×10 scale, alongside the earlier points columns.

## Behavioral stats

### Bet sizing

The detector reconstructs the pot from chips added on each action, including blinds. It classifies the first postflop bet on each street as small (up to 40% of the pot), medium (above 40% and up to 75%), or large (above 75%). It measures the share of all bets that are small and the share of medium and large bets that are large.

The first preflop raise counts as pot-sized at 95% or more of the pot-limit maximum. The calculation uses additional chips after accounting for the blind and call. An earlier limp is allowed. Type 7 all-ins add to the pot and are excluded from the sizing sample.

The histograms in `summary.json` include each bin's upper edge and have a final bin for values above the last edge. The sample has 61 bets above the reconstructed pot. The action log leaves the cause unresolved.

### Raise first in by position

Raise first in (RFI) measures how often a player opens with a raise before any player voluntarily puts chips into the pot. A limp counts as a missed raise opportunity. The detector uses the button and active seats to assign early position (EP), cutoff (CO), button (BTN) and small blind (SB). It needs the button position to record RFI.

### Responses to bets and raises

- A flop continuation bet (c-bet) opportunity occurs when the last preflop raiser can bet before anyone else bets on the flop.
- Fold to flop c-bet and flop check-raise use the response to the first bet before another player raises.
- Fold to 3Bet uses the opening raiser's response to the first re-raise, before a 4Bet.

**Playing profile** shows both accounts' rates and opportunity counts. **Scoring** shows which statistics contribute to the total. Set `bet_sizing`, `positional_rfi`, and `postflop_frequency` under `behavior_groups` in `config.json` to select which groups contribute. The CSV includes all measured rates, opportunity counts and likelihood ratio terms.

## Split-half self-test

The chronological test orders each account's hands by timestamp and uses the hand ID to break ties. It splits those hands into an earlier half and a later half. It checks whether the detector ranks two halves from the same account together. The test assumes no deliberate change in style. Both threshold tuning and validation use the same sample.

The parity test splits each account's hands by even and odd hand IDs. Both halves cover the same period. Hands with missing timestamps remain in the parity test and the full profile. The detector fits the priors to the full sample for both tests.

Precision at 100 (P@100) is the share of the first 100 pairs in the test report that match two halves of one account. The test uses the report's filter, sort order and row limit. Top-1 uses score rank for each half and measures how often the other half of the same account ranks first.

### Ablation

Each group was added separately to the five-stat model at a threshold equivalent to 20 on the current scale. A group passes with at least a 1-percentage-point chronological top-10 gain and no drop in chronological P@500. P@K is calculated using the report's threshold, mutual-rank order, score tiebreak and 2,000-row cap. Top-K hit rate and median rank use raw score ranks for each twin, with ties counted at the best shared rank.

| Configuration | Split | Top 1 | Top 10 | Top 50 | Median rank | P@100 | P@500 | P@1,000 | Twins passing |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Five stats | Chronological | 4.1% | 16.1% | 39.8% | 78.5 | 19.0% | 9.0% | 5.8% | 115 / 831 |
| Five stats | Parity | 8.5% | 29.2% | 57.9% | 34 | 39.0% | 18.0% | 12.1% | 182 / 826 |
| + Bet sizing | Chronological | 14.3% | 37.5% | 68.1% | 21 | 54.0% | 21.6% | 13.6% | 372 / 831 |
| + Bet sizing | Parity | 29.5% | 58.4% | 83.1% | 6 | 90.0% | 46.6% | 29.2% | 521 / 826 |
| + Positional RFI | Chronological | 4.6% | 18.8% | 41.8% | 70 | 24.0% | 10.0% | 7.0% | 260 / 831 |
| + Positional RFI | Parity | 10.2% | 31.4% | 60.4% | 29 | 54.0% | 20.6% | 13.1% | 379 / 826 |
| + Frequency stats | Chronological | 6.1% | 22.0% | 45.5% | 63 | 30.0% | 11.0% | 7.4% | 153 / 831 |
| + Frequency stats | Parity | 13.7% | 35.5% | 63.3% | 26 | 62.0% | 25.2% | 15.5% | 240 / 826 |
| Passing groups combined | Chronological | 16.3% | 42.0% | 69.7% | 17 | 60.0% | 26.2% | 16.6% | 450 / 831 |
| Passing groups combined | Parity | 32.8% | 60.5% | 84.9% | 5 | 93.0% | 51.0% | 32.2% | 607 / 826 |

All three groups passed and are enabled by default.

### Choosing the score threshold

The sweep uses the final model on the chronological split from 5 to 70 on the current scale, with a finer sweep near the strongest results. Selected rows are shown below. The same HM2 sample was used for group selection and threshold tuning.

| Score threshold | P@100 | P@500 | P@1,000 | Report rows |
| ---: | ---: | ---: | ---: | ---: |
| 5 | 60.0% | 26.2% | 16.6% | 2,000 |
| 20 | 60.0% | 26.2% | 16.6% | 2,000 |
| 25 | 60.0% | 26.2% | 16.7% | 2,000 |
| 27 | 60.0% | 26.2% | 16.8% | 2,000 |
| 28 | 60.0% | 26.4% | 17.0% | 2,000 |
| 29 | 60.0% | 26.4% | 16.8% | 2,000 |
| 30 | 60.0% | 26.4% | 16.5% | 2,000 |
| 35 | 60.0% | 25.4% | 15.8% | 2,000 |
| 45 | 60.0% | 22.4% | 13.4% | 1,136 |
| 50 | 60.0% | 19.4% | — | 589 |

The default is **28**. It ties for the best P@500 and has the highest P@1,000 among the tested cutoffs, with P@100 at 60%.

## iPoker parser and sample audit

Type 23 is a raise to the stated street total. A raise to 1.75 from a posted blind of 0.50 adds 1.25. Type 7 adds its full amount to the previous contribution. Its new street total determines whether the action calls, bets or raises. Blinds carry into preflop. A dealt flop counts even when the board runs out without further betting.

On the sample, parsed action amounts reconcile with the XML player `bet` in 769,270 of 769,435 player-hands (99.98%). Version 0.8 reconciled 727,280 (94.52%). Reproduce the check with `python tools/audit_ipoker.py database.pghembk`.

## Test and build

Run the tests from the repository root.

```powershell
python -m unittest discover -s tests
```

To build the portable ZIP, use 64-bit Python from python.org on Windows with Tcl/Tk installed. Run these commands from the repository root.

```powershell
python -m pip install -r requirements.txt distlib==0.4.2
python tools/build_windows.py PLO-Detector-0.9.1-Windows-x64.zip
```
