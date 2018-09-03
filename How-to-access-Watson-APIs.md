## Watson APIs

IBM provides several services for language related tasks. Notably useful to our project are the [Speech To Text](https://www.ibm.com/watson/developercloud/speech-to-text/api/v1/curl.html?curl) and the [Tone Analyzer](https://www.ibm.com/watson/developercloud/tone-analyzer/api/v3/curl.html?curl) services. 

On my [demo branch](https://github.com/capstone496/SpeechSentiments/tree/speech-to-tone-with-watson), I have invoked the two APIs above to get text transcription and recognize tones. Not shown on my branch are the private API keys used to access the services. In order to run the services you should obtain your own API keys from the services (a quick google search will show how). 

After you have obtained the keys, you can save it locally. I have defined an API for using these keys in the app via our gradle build script. All you need to do is:
- Open the `SpeechSentiments/gradle.properties` file  
- Create the following fields and supply your own user name and passwords:
```
SpeechSentimentsApp_ToneAnalyzer_username = "USERNAME"
SpeechSentimentsApp_ToneAnalyzer_password = "PASSWORD"
SpeechSentimentsApp_ToneAnalyzer_version = "2017-09-21"

SpeechSentimentsApp_Speech2Text_username = "USERNAME"
SpeechSentimentsApp_Speech2Text_password = "PASSWORD"
```

A subsequent gradle sync in Android Studio would update this information in the app and the services will become available to you when you run the app. 