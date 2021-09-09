Before the data is used to compute any statistics, we would like to preprocess it so that we operate only on relevant data. We would also like to compute statistics over some unit time period ahead of time, as computing them directly would be computationally too expensive. We will work with the subset of data available in the `samples/sample_input` directory. The procedures below are presented in the order they should be executed; most of them use the output of previous procedures as their input.

### Converting source XML to column-based format
To apply XSLT transformation extracting time-related data
from the sample, execute the `scripts/xslt_apply.sh` script in the root
of the repository. An example of this, where the time spent on the execution
is also measured, can be seen below.

```
[rumaak@rumaak parczech_speech_lengths]$ time scripts/xslt_apply.sh "samples/sample_input/ps2013-042" "samples/sample_xslt_output/ps2013-042"

real	198m6.457s
user	197m44.984s
sys	0m6.407s
[rumaak@rumaak parczech_speech_lengths]$ time scripts/xslt_apply.sh "samples/sample_input/ps2017-002" "samples/sample_xslt_output/ps2017-002"

real	3m9.099s
user	3m8.534s
sys	0m0.320s
```

The script takes two arguments - input data source directory (is expected
to contain zero or more XML files) and output directory (a single `.txt` file
is created for every `.xml` file).

### Computing statistics over audio files
Having extracted the time-related data, we can proceed to per-audio
statistics. For that, we are going to use the `per_file_statistics.py` python
script. An example of usage can be seen below.

```
(venv) [rumaak@rumaak parczech_speech_lengths]$ time scripts/per_file_statistics.py "samples/sample_xslt_output/ps2013-042/*" samples/sample_audio_statistics_output

real	0m39.421s
user	0m39.262s
sys	0m0.728s
(venv) [rumaak@rumaak parczech_speech_lengths]$ time scripts/per_file_statistics.py "samples/sample_xslt_output/ps2017-002/*" samples/sample_audio_statistics_output

real	0m3.475s
user	0m3.641s
sys	0m0.499s
```

First, note that we are using a virtual environment with packages specified
in the `requirements.txt` file. Next, notice that even though there is an
asterisk in the first argument, it is not actually used for shell pattern
matching, as there are quotes around the first argument. Rather, pattern
matching is implemented in the python script itself. Last, it is important
to note that the script accumulates statistics; running it multiple times
without deleting previously generated output thus leads to wrong results.

### Precomputing aggregated statistics
Visualizations, especially the online ones, make heavy use of statistics computed over all available data. To save computation, we can compute these statistics ahead of time - we will call this procedure _precomputation_.

```
scripts/aggregate_statistics_all.py samples/sample_audio_statistics_output samples/sample_statistics_output
```

Inside the `samples/sample_audio_statistics_output` a new directory
`precomputed` was created, with a single file - `all.txt`. This file contains
statistics for all the members of parliament computed over the totality
of data.

### Extracting personal data
It would be useful to have more information about members of parliament aside
from their ids. Two XSLT scripts and a single python script are used to
extract this type of information - `personal_data.xsl`, `affiliations.xsl`,
and `personal_data.py`.

```
xsltproc scripts/personal_data.xsl samples/sample_input/ParCzech.ana.xml >samples/sample_personal_data_output/ParCzech.ana.txt
xsltproc scripts/affiliations.xsl samples/sample_input/ParCzech.ana.xml >samples/sample_personal_data_output/ParCzech.ana_affiliations.txt
scripts/personal_data.py samples/sample_personal_data_output/ParCzech.ana.txt samples/sample_personal_data_output/ParCzech.ana_affiliations.txt samples/sample_personal_data_output/
```

The result of applying these scripts is the `ParCzech.ana.json` file in the
`samples/sample_personal_data_output/` directory. This file aggregates
personal data of all speakers.



