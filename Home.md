## Watch demo Video

## Introduction

## Getting Started

## Directory

## DataBase and DataSource
DataBase: Real-time Firebase
</br>
DataSource: [AI hub](https://www.aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=realm&dataSetSn=103)

## Model Documentation

## FAQ

## Resources


application that get the speech by the mic and make the text by STT.
then show the result by the sign language video

## SplashActivity
the first activity that user meet when he or she turn on the application.

## MainActivity(STT)
STT library is in this Activity. the user meet this after the splash activity and be required to push the button and say something
that user want to translate in Korean sign language.

## Kkma(NLP)
Kkma library(NLP model made by the Seoul Nation University) is in this activity. this activity will analyze the sentence
and check the component by the grammar then remove the postposition.

## TranslationActivity
user will watch the result video(sign language) in this activity.
result is consist of two hands and one full body.

## firebase
this application use the firebase as a server.
so the app can request the video to firebase.
the key is integer which is the index of the word table(which is matching with the firebase storage's word number)