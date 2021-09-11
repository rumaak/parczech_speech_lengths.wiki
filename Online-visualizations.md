Important note: the reader is highly advised to read the [Data preprocessing](https://github.com/rumaak/parczech_speech_lengths/wiki/Data-preprocessing) wiki page before proceeding to this one.

Computing and visualizing statistics on a web page.

### Server start and configuration
To start the server, navigate to the root of this repository and execute the `scripts/start_server.sh` script.

```
(venv) [rumaak@rumaak parczech_speech_lengths]$ scripts/start_server.sh
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [937808] using watchgod
INFO:     Started server process [937810]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
```

### Accessing and using the web page
As of right now, only a partial implementation of the server API is available. However, we can still inspect and test the API even without front-end set up. To do that, visit the `http://127.0.0.1:8000/docs` page. Currently implemented routes can be found there, but note that not all of them are completely implemented.

As an example, take the `/single/interval` route. Clicking on the corresponding bar expands a panel with details. Click on `Try it out` and paste the following request into the `Request body` field:

```
{
  "MoP": "JaroslavFaltynek.1962",
  "start": "2016-03-01T13:58:00",
  "end": "2016-03-23T14:02:00"
}
```

After clicking the `Execute` button a `200` response should be received with the following contents:
```
{
  "speaking_time": {
    "regular": [
      [
        "Speaker",
        "Words",
        "Sentences",
        "Paragraphs",
        "Utterances"
      ],
      [
        "JaroslavFaltynek.1962",
        0.050505555555555554,
        0.06216388888888889,
        0.07344722222222223,
        0.07478055555555556
      ]
    ]
  },
  "relative_diff": {
    "regular": [
      [
        "Speaker",
        "Utterance vs paragraph",
        "Paragraph vs sentence",
        "Sentence vs word"
      ],
      [
        "JaroslavFaltynek.1962",
        0.01782994688161658,
        0.15362505200257176,
        0.1875418919522767
      ]
    ]
  },
  "unanchored": {
    "regular": [
      [
        "Speaker",
        "Unanchored"
      ],
      [
        "JaroslavFaltynek.1962",
        0.10311284046692606
      ]
    ]
  },
  "wpm": {
    "regular": [
      [
        "Speaker",
        "Words per mminute"
      ],
      [
        "JaroslavFaltynek.1962",
        114.55740871438654
      ]
    ]
  }
}
```