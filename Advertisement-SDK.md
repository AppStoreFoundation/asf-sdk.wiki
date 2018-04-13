## Getting Started

To integrate the Advertisement SDK you only need to create an instance of the AdsSdk interface.
In the sample code we create the Advertisement SDK instance in the Application class by creating the SDK singleton. Afterwards you only need to initialise the proof of attention process.

```
  @Override public void onCreate() {
    super.onCreate();

   AdvertisementSdkSingleton.create(this, true);
    AdvertisementSdkSingleton.getAdsSdk().init(this);
  }

```
The debug flag will set the Advertisement SDK to use the testnet (Ropsten) instead of the mainnet.

Please note that the calling of the init() is required to be done as soon as possible and for that reason we recommend doing it on the onCreate() of the Application class so the SDK is aware of the application's Activities life cycle.

After the SDK configuration and initialisation and as soon as any Activity or your application is started, the SDK will be able to detect when your application is in the foreground and will handle the Proof of Attention (PoA) process.