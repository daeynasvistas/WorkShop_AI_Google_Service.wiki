
```Java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_natural);

//(...)
    naturalLanguageService = new CloudNaturalLanguage.Builder(
       AndroidHttp.newCompatibleTransport(), new AndroidJsonFactory(),null)
        .setCloudNaturalLanguageRequestInitializer(new CloudNaturalLanguageRequestInitializer(API_KEY))
        .build();

//(...)
```