Welcome to the MultiCloudPhone2 wiki!
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.example.multicloudphone"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.example.multicloudphone"
        minSdk = 26
        targetSdk = 35
        versionCode = 1
        versionName = "0.1.0"
    }
}