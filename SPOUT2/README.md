# SPOUT2 training stages

Settings files for the two spout tasks, one folder per task. Load a file in `SPOUT2.mlapp` with `Load settings`. Each stage lists what changes from the stage before.

| Task | Stage | What it does |
|---|---|---|
| LLLR_uninstructed | [Stage 1](LLLR_uninstructed/LLLR_uninstructed_stage1_Settings.csv) | Pavlovian task: a 75 ms cue (4 kHz, the same for both sides), then a reward on the spout of the current block. The next trial starts after the animal licks that spout. Blocks of 10 to 15 trials, ends after 100 rewards. |
| LLLR_uninstructed | [Stage 2](LLLR_uninstructed/LLLR_uninstructed_stage2_Settings.csv) | LL/LR task: after the same cue, lick the spout of the current block within 10 s. Blocks of 8 trials, a free reward after 4 failed trials in a row, a lick in the ITI restarts it. |
| LLLR_uninstructed | [Stage 3](LLLR_uninstructed/LLLR_uninstructed_stage3_Settings.csv) | Blocks of 6 to 7 correct trials, response window 6 s, a lick during the cue restarts the trial. Ends after 40 omissions in a row. |
| LLLR_uninstructed | [Stage 4](LLLR_uninstructed/LLLR_uninstructed_stage4_Settings.csv) | Response window 3 s. |
| LLLR_uninstructed | [Stage 5](LLLR_uninstructed/LLLR_uninstructed_stage5_Settings.csv) | Blocks of 4 to 5 correct trials, a free reward after 6 failed trials in a row. |
| LLLR_uninstructed | [Stage 6](LLLR_uninstructed/LLLR_uninstructed_stage6_Settings.csv) | Blocks of 4 to 8 correct trials. |
| LLLR_instructed | [Stage 1](LLLR_instructed/LLLR_instructed_stage1_Settings.csv) | LL/LR task with instructed cues: a 50 ms tone on the left (3 kHz) or right (12 kHz) speaker, lick that spout within 1 s. Blocks of 60 correct trials, a lick in the ITI restarts it. Ends after 240 rewards. |
| LLLR_instructed | [Stage 2](LLLR_instructed/LLLR_instructed_stage2_Settings.csv) | Blocks of 1 to 3 correct trials, so the side changes often. Ends after 10 omissions in a row. |
| LLLR_instructed | [Stage 3](LLLR_instructed/LLLR_instructed_stage3_Settings.csv) | Response window 750 ms, no reward outcome 3 s, ITI 1.5 to 3 s. |
| LLLR_instructed | [Stage 4](LLLR_instructed/LLLR_instructed_stage4_Settings.csv) | Response window 500 ms, no reward outcome 6 s, ITI 2 to 4 s. |
| LLLR_instructed | [Stage 5](LLLR_instructed/LLLR_instructed_stage5_Settings.csv) | Block length counts all trials, not only correct trials. |
| 2ABT | [Stage 1](2ABT/2ABT_stage1_Settings.csv) | LL/LR task with the same 5 kHz cue for both sides: lick the spout of the current block. Blocks of 20 correct trials, every correct choice rewarded, a lick in the ITI restarts it. |
| 2ABT | [Stage 2](2ABT/2ABT_stage2_Settings.csv) | Two armed bandit: blocks reverse at random after 20 to 60 trials. The correct spout is rewarded on 90 percent of choices, the other spout on 10 percent. |
| 2ABT | [Stage 3](2ABT/2ABT_stage3_Settings.csv) | Reward on 80 percent of correct and 20 percent of wrong choices. |
| Delayed-Response | [Stage 1](Delayed-Response/Delayed-Response_stage1_Settings.csv) | Instructed cue (1150 ms, left 12 kHz, right 3 kHz), a 1 ms delay, a 100 ms start cue (6 kHz), then lick the cued spout within 1.5 s. A lick during the cue or delay restarts the trial. Blocks of 1 to 3 trials. |
| Delayed-Response | [Stage 2](Delayed-Response/Delayed-Response_stage2_Settings.csv) | Delay 300 ms. |
| Delayed-Response | [Stage 3](Delayed-Response/Delayed-Response_stage3_Settings.csv) | Delay 600 ms. |
| Delayed-Response | [Stage 4](Delayed-Response/Delayed-Response_stage4_Settings.csv) | Delay 900 ms. |
| Delayed-Response | [Stage 5](Delayed-Response/Delayed-Response_stage5_Settings.csv) | Delay 1200 ms. |
| Pavlovian | [Stage 1](Pavlovian/Pavlovian_stage1_Settings.csv) | No cue: the spout of the current block is rewarded on every trial, and the side switches every 10 trials. ITI 8 s, 250 trials. |
