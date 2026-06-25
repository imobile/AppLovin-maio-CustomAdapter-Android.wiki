# AppLovin MAXカスタムアダプター（Android）導入手順書

## 確認済みSDKバージョン

- **maio SDK**： 2.0.8
- **AppLovin MAX SDK**： 13.6.3
- **AppLovin-maio-CustomAdapter-Android**： 2.0.8.0.0

※ カスタムアダプターはmaio SDKとは独立してアップデートが行われます。公式アダプターのように、SDKのバージョン番号を元にした採番はされませんので、一対一の対応はしていません。機能追加や不具合修正に伴い、maio SDKもしくはカスタムアダプターの片方のみがバージョンアップされる場合があります。最新のバージョンは上記（またはリリースノート）をご確認ください。

## AppLovin MAX管理画面登録手順

### 1. カスタムネットワークを登録する

1. AppLovin MAX管理画面の**MANAGE > Networks**を開き、ページ最下部の**Click here to add a Custom Network**をクリックしてください。
   ![STEP1-1](https://github.com/user-attachments/assets/593625f6-a734-4284-8fa8-d5c063466492)
2. **Custom Network Name**と**Adapter Class Name**を入力してください。
   ![STEP1-2](https://github.com/user-attachments/assets/a9e52878-9dbf-46ee-a6cd-4234f52a1b4b)
    1. OSを分けずに登録する場合
        - **Custom Network Name**： maioであると認識できる任意の名称 （例）maio_CustomAdapter
        - **iOS Adapter Class Name**： `AppLovinMaioMediationAdapter`
        - **Android / Fire OS Adapter Class Name**： `jp.maio.adapter.applovin.AppLovinMediationAdapter`
    2. OSを分けてAndroidのみを登録する場合
        - **Custom Network Name**： maioであると認識できる任意の名称 （例）maio_CustomAdapter
        - **Android / Fire OS Adapter Class Name**： `jp.maio.adapter.applovin.AppLovinMediationAdapter`
3. **Save**ボタンをクリックしてください。**Manage Networks**に登録内容が反映されていれば完了です。

### 2. Ad Unitでmaioを設定する

1. <strong>MANAGE > Ad Units（MAX Ad Units）</strong>を開いてください。
   ![STEP2-1](https://github.com/user-attachments/assets/be79bb8d-7e15-49c1-9098-520e860083fd)
2. アプリを選択し、**Custom Networks**からmaioを選択してください。
   ![STEP2-2](https://github.com/user-attachments/assets/60812adf-a0aa-4be2-9c26-009f7187bdf0)
3. **Status**を有効にし、以下の項目を入力してください。
   ![STEP2-3](https://github.com/user-attachments/assets/a7cf46de-64e9-4580-8453-1199b32b5290)
    - **App ID**： 任意。
    - **Placement ID**： maioのゾーンID。maio管理画面の「ゾーン管理」からご確認いただけます。
      ※現在maio管理画面でご登録いただけるのは、動画リワード/動画インタースティシャルのみになります。バナー/MRECの利用を希望される場合は、担当営業までご連絡ください。
    - **Custom Parameters**： 入力不要。
    - **CPM Price**
        - リワード / インタースティシャル： maio管理画面の「ゾーン管理」のフロアプライス（CPM）からご確認いただくか、担当営業までご連絡ください。
        - Banner / MREC： maio管理画面レポートの実績CPMをご参考にいただくか、担当営業までご連絡ください。
    - **Country Targeting**： 任意。

## 実装手順

### 1. カスタムアダプターを導入する

> [!NOTE]
> 本項では記述を簡潔にするため、GradleをGroovyで記述し、バージョンカタログも使用していません。
> 
> Kotlin Scriptを利用している場合や、バージョンカタログを使用している場合は、本項の内容を適宜読み替えてください。

1. プロジェクトレベルの`build.gradle`に以下の内容を追加します。
   ```groovy
   allprojects {
       repositories {
           google()
           mavenCentral()
           maven { url "https://imobile-maio.github.io/maven" }
       }
   }
   ```
2. アプリレベルの`build.gradle`に以下の内容を追加します。
   ```groovy
   dependencies {
        implementation 'com.applovin:applovin-sdk:+'
        implementation 'com.maio:android-sdk-v2:+'
        implementation 'com.maio:android-applovin-mediationadapter:+@aar'
   }
   ```

>[!TIP]
> バージョンを指定せずに記述することで、その時点でリリースされている最新のカスタムアダプター、およびmaio SDKが導入されます。

### 2. SDKを初期化する

以下のドキュメントを参考に、起動時のActivityやApplicationの`onCreate`メソッド内でSDKを初期化してください。SDK Keyにつきましては、AppLovinダッシュボードの**Account > General > Keys**にてご確認ください。

https://developers.applovin.com/ja/max/android/overview/integration/#max-sdk%E3%82%92%E5%88%9D%E6%9C%9F%E5%8C%96-1

### 3. 広告表示処理を実装する

以下のドキュメントを参考に、広告表示処理を実装してください。ユニットIDにつきましては、AppLovinダッシュボードの<strong>MANAGE > Ad Units（MAX Ad Units）</strong>にてご確認ください。

- [リワード広告](https://developers.applovin.com/ja/max/android/ad-formats/rewarded-ads/)
- [インタースティシャル広告](https://developers.applovin.com/ja/max/android/ad-formats/interstitial-ads/)
- [バナーおよびMREC広告](https://developers.axon.ai/ja/max/android/ad-formats/banner-and-mrec-ads/)

## maio動作確認時の注意点

- カスタムネットワークでは、AppLovin MAXのMediation Debuggerの機能はご利用いただけません。
- 動作確認はテスト用ユニットを発行し、Placement IDに以下のゾーンEIDを設定してお試しください。
    - **リワード**
        - **Placement ID**： `DemoPublisherZoneForAndroid`
    - **インタースティシャル**
        - **Placement ID**： `DemoPublisherZoneSkippableForAndroid`
    - **Banner**
        - **Placement ID**： `AndDemoBanner320x50`
    - **MREC**
        - **Placement ID**： `AndDemoBanner300x250`

>[!CAUTION]
> AppLovin MAXの管理画面で、Test DeviceのTest Modeが設定されている場合はオフにしてください。
