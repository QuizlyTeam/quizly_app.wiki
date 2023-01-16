## How to install the app? 
> ❗ **NOTICE** ❗ \
> You need to add `.env` to the `lib` directory, to access functions that use Firebase.
> It looks like this:
>```
>ANDROID_API_KEY = 
>ANDROID_APP_ID = 
>MESSAGING_SENDER_ID =  
>PROJECT_ID = 
>DATABASE_URL = 
>STORAGE_BUCKET =  
>IOS_API_KEY = 
>IOS_APP_ID = 
>IOS_ANDROID_CLIENT_ID = 
>IOS_IOS_CLIENT_ID = 
>IOS_BUNDLE_ID = 
>```
>Also don't forget to add `- lib/.env` in your assets in `pubspec.yaml`
1. Open your favourite code editor ( for example Visual Studio Code or Android Studio ). Our guide is modeled on Android Studio IDE.
2. Make sure you have installed flutter on your device and it doesn`t cause any problem. To check that type:
```
flutter doctor -v
```  
  &nbsp; &nbsp; in terminal of your code editor or your system`s terminal.

3. Install device emulator in your editor ( We recommend Pixel 4 with release name "R" running on android 11 and ABI x86 ).<br/>


4. In the terminal type:
```
git clone https://github.com/QuizlyTeam/quizly_app.git
```
5. Once the cloning has ended type in terminal:
```
flutter pub get
```
6. Open your emulator. 
7. Type 
```
flutter run 
``` 
&nbsp; &nbsp; or just click the green play button at the top
