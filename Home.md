# OPEN8 Ad Platform SDK（Android）導入手順

## 対応環境
Android API level 16 (version 4.1 Jelly Bean) 以降

## 必要環境
* Android API level 16以降対応のAndroidアプリ
* Android Studio v2.2.0以降
* 株式会社オープンエイトより発行されたApp Key

## SDKをダウンロードする
モジュールのbuild.gradleのdependencies内に以下のコードを追加してください。

    allprojects {
        repositories {
            maven { url "https://dl.bintray.com/open8inc/Open8AdSDK" }
            maven { url "https://maven.google.com" }
        }
    }

    dependencies {
        compile 'com.open8.sdklib:open8-sdk:x.x.x'
    }    

※ x.x.xの部分はバージョン番号で置き換えて下さい。例）1.0.0

## インフィード広告導入手順
[[日本語|インフィード型動画広告]] | [[英語|Infeed Video Ad Integration example]]