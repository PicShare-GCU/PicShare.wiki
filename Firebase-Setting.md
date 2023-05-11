# 01 How to connect Firebase with Android Studio
* ## `Step 1` Create a Firebase project
  * First, enter the [Firebase console page.](https://console.firebase.google.com/) 
  * After logging in, the following screen will appear.
    > <img width="50%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/983a6f3c-4249-4434-88be-77466179a9bc">

  * Add project.

* ## `Step 2` Get google-service.json file
  * When project creation is completed, the following window appears in the main center. Since we are connecting with Android, click Android.

    > <img width="50%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/ac7677b7-9fa1-4e98-a7ca-1e0dc43386d5">

  * Enter the same package name of your project in the Android package name.

    * _**Please note.** In the picture, the package name is set to 'example', but the actual package name of our project is 'cockmate'._


    > <img width="50%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/86105e8f-2029-430b-bb98-5b6190f402fd"> 

    > <img width="50%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/1d86c188-1d5e-48c1-bc02-441abd7f67c2">

  * And you can get google-services.json file.
    * _"google-service.json" file is required for Android project to access Firebase. This file is a certificate issued by Firebase, and contains several API keys required by Firebase._

* ## `Step 3` Insert .json file into Android Studio project
  * Click the down arrow at the top left of Android Studio and select Project.

    > <img width="30%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/73763328-4276-40ed-84c8-6b8b438a3298">

  * Put the downloaded google-services.json in the app file

    > <img width="30%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/b132514d-ab79-46e4-9bd3-b518b5761c08">


* ## `Step 4` Add Firebase SDK
  * Again, click the down arrow at the top left, select Android, and click bulid.gradle (Project).

    > <img width="35%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/6003fc95-ec09-4242-90e6-614de08c9bcc">

  * Write the code like below.
 
``` 
buildscript {
    repositories {
        google()
        mavenCentral()
    }
    dependencies {
        classpath 'com.google.gms:google-services:4.3.14'
    }
}

plugins {
    id 'com.android.application' version '7.1.3' apply false
    id 'com.android.library' version '7.1.3' apply false
}

task clean(type: Delete) {
    delete rootProject.buildDir
}
```
  *
    * Click Sync Now
      > <img width="70%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/2b03ea18-77ae-45b4-9350-c607006d402f">

    * Edit build.gradle(Module)
      > <img width="35%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/7bfc3799-4130-434b-aaa2-d7c28542edb3">

    * Write the code like below.

```
plugins {
    id 'com.android.application'
    //id 'com.google.gms.google-services'
}

android {
    compileSdk 32

    defaultConfig {
        applicationId "com.example.cockmate"
        minSdk 21
        targetSdk 32
        versionCode 1
        versionName "1.0"

        testInstrumentationRunner "androidx.test.runner.AndroidJUnitRunner"

        multiDexEnabled true
    }

    buildFeatures {
        viewBinding = true
    }

    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}

apply plugin: 'com.google.gms.google-services'

dependencies {

    implementation platform('com.google.firebase:firebase-bom:31.0.1')
    implementation 'com.google.firebase:firebase-analytics'
    implementation 'com.google.firebase:firebase-auth-ktx'
    implementation 'com.google.android.gms:play-services-auth:20.3.0'
    implementation 'androidx.multidex:multidex:2.0.1'
    implementation 'androidx.recyclerview:recyclerview:1.2.1'

    implementation 'androidx.appcompat:appcompat:1.5.1'
    implementation 'com.google.android.material:material:1.7.0'
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'
    implementation 'com.google.firebase:firebase-database:20.0.0'
    implementation 'com.google.firebase:firebase-firestore:24.4.0'
    testImplementation 'junit:junit:4.13.2'
    androidTestImplementation 'androidx.test.ext:junit:1.1.3'
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.4.0'

    implementation 'com.google.firebase:firebase-storage:20.1.0'

    // 리사이클러뷰
    implementation 'androidx.recyclerview:recyclerview:1.0.0'
    implementation "androidx.recyclerview:recyclerview:1.1.0"

    // glide 라이브러리
    implementation 'com.github.bumptech.glide:glide:4.11.0'
    annotationProcessor 'com.github.bumptech.glide:compiler:4.11.0'

    implementation 'com.google.firebase:firebase-auth:21.1.0'

    implementation 'androidx.swiperefreshlayout:swiperefreshlayout:1.1.0'

    implementation 'androidx.preference:preference:1.2.0'
    implementation 'androidx.preference:preference-ktx:1.2.0'
    implementation 'androidx.lifecycle:lifecycle-viewmodel-ktx:2.5.1'

    // camera
    implementation fileTree(dir: "libs", include: ["*.jar"])
    def camerax_version = "1.0.0-alpha05"
    implementation "androidx.camera:camera-core:$camerax_version"
    implementation "androidx.camera:camera-camera2:$camerax_version"
    // pytorch
    implementation 'org.pytorch:pytorch_android_lite:1.10.0'
    implementation 'org.pytorch:pytorch_android_torchvision_lite:1.10.0'

    // komoran - 형태소 분석
    implementation('com.github.shin285:KOMORAN:3.3.4') {
        exclude group: 'com.github.shineware', module: 'commons'
        exclude group: 'com.github.shineware', module: 'aho-corasick'
    }

    // onnxruntime
    implementation 'com.microsoft.onnxruntime:onnxruntime-android:latest.release'

}
```
  *
    * Click Sync Now

    * Add internet permission to manifest.
 ```
 <uses-permission android:name="android.permission.INTERNET" />
 ```

# 02 Authentication

* ### Click Sign-in method. And enable "Email/Passwaor" and "Google"

  > <img width="50%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/743a3105-1b69-4027-9a95-9471b19a5628">

  > <img width="50%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/9be7f442-3eca-48df-afb9-01301b586c5c">

# 03 Realtime Database
It is used to store member registration information.

* ### Modifying the rule as follows

  > <img width="40%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/05176956-63cc-474e-9c27-d2fc0c1edfb2">

# 04 Cloud Firestore
It is used to store each information of login, post, and comment.

* ### Modifying the rule as follows

  > <img width="40%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/5e4c5d45-b332-4db2-baef-02846a925a5c">

# 05 Storage
Used to store images.

* ### Modifying the rule as follows

  > <img width="40%" alt="image" src="https://github.com/PicShare-GCU/PicShare/assets/49439405/998dddb6-839a-43d4-a5c0-322d5772e094">


