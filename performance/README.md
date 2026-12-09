# Performance Configs

- Baseline config: `base_operan_georing_avhrr_forecasting_highres.yml`

This repository is checked out inside the WeatherGenerator directory, as `weathergen-configs/`
(for example with `git worktree add`), and the configs refer to their streams as
`./weathergen-configs/streams/...`. Launch with `--config-dir weathergen-configs`: the launcher
copies only git-tracked files and the yml files under `--config-dir` into the job, so the
streams folders reach the job only this way.

Use the baseline as your base config. Override the necessary config arguments in other config files. Launch stacked:

```
../WeatherGenerator-private/hpc/launch-slurm.py \
    --nodes="${nodes}" --time=10:00 \
    --config-dir weathergen-configs \
    --base-config weathergen-configs/performance/base_operan_georing_avhrr_forecasting_highres.yml \
    --config \
        "weathergen-configs/performance/custom_config_stack_1.yml" \
        "weathergen-configs/performance/custom_config_stack_2.yml" \
```
E.g.,

```
../WeatherGenerator-private/hpc/launch-slurm.py \
    --nodes=1 --time=10:00 \
    --config-dir weathergen-configs \
    --base-config weathergen-configs/performance/base_operan_georing_avhrr_forecasting_highres.yml
```
or
```
../WeatherGenerator-private/hpc/launch-slurm.py \
    --nodes=1 --time=10:00 \
    --config-dir weathergen-configs \
    --base-config weathergen-configs/performance/base_operan_georing_avhrr_forecasting_highres.yml \
    --config \
        "weathergen-configs/performance/operan_1280.yml"
```