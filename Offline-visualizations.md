Important note: the reader is highly advised to read the [Data preprocessing](https://github.com/rumaak/parczech_speech_lengths/wiki/Data-preprocessing) wiki page before proceeding to this one.

Computing and visualizing statistics. Plots and aggregated statistics are saved to the `samples/sample_statistics_output/` directory;  results are presented in the `docs/statistics_examples/` directory.

### Precomputed data
Because we already did some precomputation as a part of the preprocessing, we already have some statistics computed; to be precise, statistics over the totality of data are available in the `samples/sample_audio_statistics_output/precomputed/all.txt` file. 

To visualize these results, we use the `scripts/plot_statistics.py` script.

```
scripts/plot_statistics.py samples/sample_statistics_output/precomputed/all.txt samples/sample_statistics_output/precomputed/plots/JaroslavFaltynek.1962 term JaroslavFaltynek.1962
```

The meaning of each argument is described in the script. The line above will produce plots of precomputed statistics for MoP with id
`JaroslavFaltynek.1962`. We can thus obtain some basic statistics about any MoP.

### Custom time interval
If we want to obtain statistics over a custom interval, we have to first aggregate relevant data from the statistics computed over audio files. Let's compute statistics over interval from `2016-03-01T13:58:00` to `2016-03-23T14:02:00`.

```
scripts/aggregate_statistics_interval.py samples/sample_audio_statistics_output samples/sample_statistics_output 2016-03-01T13:58:00 2016-03-23T14:02:00
```

Executing the line above leads to statistics being computed in the same
manner as before, with the only difference that only the audio files from
the specified time interval are included. The results are saved into a
directory whose name reflects the time period over which the statistics
are computed.

Now we are going to plot these results. Running

```
scripts/plot_statistics.py samples/sample_statistics_output/201603011358-201603231402/all.txt samples/sample_statistics_output/201603011358-201603231402/plots/JaroslavFaltynek.1962 speaker JaroslavFaltynek.1962
```

results in plots of the statistics over the given time interval for MoP with id `JaroslavFaltynek.1962`. Moreover, we can specify multiple MoPs:

```
scripts/plot_statistics.py samples/sample_statistics_output/201603011358-201603231402/all.txt samples/sample_statistics_output/201603011358-201603231402/plots/multiple speaker JaroslavFaltynek.1962 JiriStetina.1941
```

This enables us to compare the statistics between multiple MoPs.

Comparing between multiple selected MoPs is nice, but we would like to have
some default interesting selection of MoPs to plot the data for. Top
performers in terms of individual metrics would seem like a good start. We
are thus going to plot those:

```
scripts/plot_top.py samples/sample_statistics_output/201603011358-201603231402/all.txt samples/sample_statistics_output/201603011358-201603231402/plots/top
```