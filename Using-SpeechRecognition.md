# [SpeechRecognition](https://pypi.org/project/SpeechRecognition/)
`$pip install SpeechRecognition`

## For Macos:
`$pip install pyaudio`

## For Debian-derived Linux distributions:
`$sudo apt-get install python-pyaudio python3-pyaudio`

### If version is too old:
`sudo apt-get install portaudio19-dev python-all-dev python3-all-dev && sudo pip install pyaudio` (replace `pip` with `pip3` if using Python 3).

`import speech_recognition as sr`

` r = sr.Recognizer()`

## With Sphinx:
Straight use it

## With Google Cloud Speech API:

`$pip install --upgrade gcloud`

`$pip install --upgrade google-api-python-client`

[Google Cloud Speech-to-Text](https://cloud.google.com/speech-to-text/)

### Using these codes:
`import requests`

`import json`

`with open(r"google_cloud/service-account-file.json", "r") as f:
    credentials_json = f.read()`

`print("Google Speech Recognition thinks you said " + r.recognize_google_cloud(audio, credentials_json=credentials_json))`
