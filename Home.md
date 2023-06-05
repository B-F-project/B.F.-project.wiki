# Barrier free application for deaf

## Contributor
202035301 Seongyeon Kang
<br>
202035353 Soyeon You
<br>
201934240     Mina Lee
<br>
202035346 Eunji Shin

## Watch demo Video
https://www.youtube.com/watch?v=dgLG6T18XZI&feature=youtu.be

## Introduction
Barrier free application for deaf is an Android application developed in Kotlin that aims to provide a user-friendly and accessible platform for individuals with hearing impairments. The application utilizes various technologies such as **Speech-to-Text (STT)** and **Natural Language Processing (NLP)** to enhance communication and improve accessibility for deaf users.

## Getting Started
To use the barrier-free application for the hearing impaired, download and install it on your Android device through Android Studio. Once installed, launch the application and follow the on-screen instructions to use it, referring to the guide videos as needed.

## Directory
```
B.F.-project/
.
├── app
│   ├── build.gradle
│   ├── proguard-rules.pro
│   └── src
│       ├── androidTest
│       │   └── java
│       ├── main
│       │   ├── assets
│       │   ├── java
│       │   │   └── com
│       │   │       └── example
│       │   │           └── bfproject
│       │   │               ├── activities
│       │   │               ├── adapters
│       │   │               ├── models
│       │   │               └── utilities
│       │   └── res
│       │       ├── drawable
│       │       ├── layout
│       │       ├── mipmap-anydpi-v26
│       │       ├── mipmap-hdpi
│       │       ├── mipmap-mdpi
│       │       ├── mipmap-xhdpi
│       │       ├── mipmap-xxhdpi
│       │       └── values
│       └── test
│           └── java
└── build.gradle
```

## DataBase and DataSource
DataBase: Real-time Firebase
A barrier-free application for the deaf utilizes a real-time Firebase database to store and retrieve sign language video data.
<br>
<br>
DataSource: [AI hub](https://www.aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=realm&dataSetSn=103)

## Model Documentation
Barrier-free applications for the hearing impaired incorporate the following models

Speech-to-text (STT): The application uses the Google Speech-to-Text (STT) model to convert spoken language to written text. Google STT uses advanced machine learning algorithms to accurately convert speech to text in real time.

Natural language processing (NLP): The application uses Kkma morphological tokenization and lematization models for natural language processing. These models analyze transcribed text and break it down into its component parts, such as words and grammatical structures. This analysis allows the application to improve the accuracy of the video output.

## UI/UX & Features
home view
<img width="476" alt="스크린샷 2023-06-05 오후 8 27 58" src="https://github.com/B-F-project/B.F.-project/assets/71324520/2d79ef19-f6bf-466d-bc46-5773f815f085">

translation view
<img width="777" alt="스크린샷 2023-06-05 오후 8 28 10" src="https://github.com/B-F-project/B.F.-project/assets/71324520/1ab66313-9b99-4ecd-8196-2a251106c10f">

result view
<img width="793" alt="스크린샷 2023-06-05 오후 8 28 25" src="https://github.com/B-F-project/B.F.-project/assets/71324520/4f7023b6-24e4-4227-90e3-30956c4fcae4">

## FAQ
Q. How accurate is the speech-to-text transcription?
<br>
A. The accuracy of the speech-to-text transcription depends on various factors such as the quality of the audio input, background noise, and the clarity of the speaker's speech. While the application utilizes advanced speech recognition algorithms, it is important to note that some inaccuracies may occur, especially in challenging audio environments.

<br>
<br>
Q.
<br>
A.

## Resources
[Kkma library] http://kkma.snu.ac.kr/documents/
<br>
[Google STT API] https://cloud.google.com/speech-to-text?utm_source=google&utm_medium=cpc&utm_campaign=japac-KR-all-en-dr-BKWS-all-hv-trial-PHR-dr-1605216&utm_content=text-ad-none-none-DEV_c-CRE_631194514014-ADGP_Hybrid%20%7C%20BKWS%20-%20BRO%20%7C%20Txt%20~%20AI%20&%20ML_Speech-to-Text_google%20speech_get-KWID_43700076521336898-kwd-1148277301165&userloc_1009875-network_g&utm_term=KW_get%20google%20speech&gclid=Cj0KCQjw7PCjBhDwARIsANo7CgkQ6CkGRsknvIYFqTCElMT9E11fRm0UJR2WXa6TYaU1dQSVsjwPHn8aAitJEALw_wcB&gclsrc=aw.ds&hl=ko