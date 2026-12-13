# SPOUT1 training stages

Settings files for the one spout tasks, one folder per task. Load a file in `SPOUT1.mlapp` with `Load settings`. Each stage lists what changes from the stage before.

| Task | Stage | What it does |
|---|---|---|
| Go-NoGo | [Stage 1](Go-NoGo/Go-NoGo_stage1_Settings.csv) | Lick training with the ratio task: one lick within 1 s after the cue gives a reward. ITI 8.5 s, 30 min. |
| Go-NoGo | [Stage 2](Go-NoGo/Go-NoGo_stage2_Settings.csv) | Go-Nogo task with Go trials only: one lick within 1 s after the cue gives a reward. 60 min. |
| Go-NoGo | [Stage 3](Go-NoGo/Go-NoGo_stage3_Settings.csv) | Go and Nogo blocks of 1 to 3 trials. Go: one lick within 1 s. Nogo: no lick for 250 ms. A wrong trial gives a 4.5 s no reward outcome. |
| Go-NoGo | [Stage 4](Go-NoGo/Go-NoGo_stage4_Settings.csv) | Nogo: no lick for 500 ms. |
| Go-NoGo | [Stage 5](Go-NoGo/Go-NoGo_stage5_Settings.csv) | Nogo: no lick for 1 s. |
| Stop-Signal | [Stage 1](Stop-Signal/Stop-Signal_stage1_Settings.csv) | Lick training with the ratio task: one lick after a 100 ms cue gives a reward. ITI 6.5 to 7.5 s. |
| Stop-Signal | [Stage 2](Stop-Signal/Stop-Signal_stage2_Settings.csv) | One lick within 1.5 s. A miss gives a 45 s no reward outcome. |
| Stop-Signal | [Stage 3](Stop-Signal/Stop-Signal_stage3_Settings.csv) | Stop-signal task: 3 to 5 reward trials, then one stop trial. Response window 1 s. The stop cue comes at the start of the response window (stop onset 0 ms). |
| Stop-Signal | [Stage 4](Stop-Signal/Stop-Signal_stage4_Settings.csv) | 1 to 5 reward trials before each stop trial. Stop onset drawn from 0, 21, 42 or 63 ms. No reward outcome back to 3 s. |
| FR | [Stage 1](FR/FR_stage1_Settings.csv) | Fixed ratio 1: one lick after the cue gives a reward. ITI 5 s, 30 trials. |
| FR | [Stage 2](FR/FR_stage2_Settings.csv) | Fixed ratio 3. |
| FR | [Stage 3](FR/FR_stage3_Settings.csv) | Fixed ratio 5. |
| PR | [Stage 1](PR/PR_stage1_Settings.csv) | Progressive ratio starting at 1 lick, about 22 percent more licks every trial, 5 min to finish each ratio. The session ends at the first omission. |
| Pavlovian | [Stage 1](Pavlovian/Pavlovian_stage1_Settings.csv) | CS plus rewarded on 90 percent of trials, CS minus never. 1 s cue, reward 1 s after the cue, 10 percent free rewards without a cue. ITI 60 s, 400 trials. |
