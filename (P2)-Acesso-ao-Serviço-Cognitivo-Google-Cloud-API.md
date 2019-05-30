## Acesso à internet
### AndroidManifest.xml (2)

inserir antes da TAG "application"
```xml
    <uses-permission android:name="android.permission.INTERNET" />
```

### Build.gradle (3)
Adicionar dependências
1. **okhttp3**  irá permitir aceder ao serviço (Recomendo Retrofit numa app de produção, mas neste caso é mais simples de utilizar na explicação). Mas pode perfeitamente efectuar o envio JSON e receber resposta com a sua própria implementação.

2. **com.google.apis** Para demonstrar a utilização da própria "implementation" da google


```Java
dependencies {
    implementation fileTree(dir: 'libs', include: ['*.jar'])
    implementation 'com.android.support:appcompat-v7:28.0.0'
    implementation 'com.android.support.constraint:constraint-layout:1.1.3'
    implementation 'com.android.support:design:28.0.0'
    // ----------- Cenas do Workshop Natural (não obrigatória)----------------------------
    implementation 'com.jakewharton:butterknife:8.7.0'
    annotationProcessor 'com.jakewharton:butterknife-compiler:8.7.0'

    // ----------- Cenas do Workshop Vision----------------------------
    implementation 'com.squareup.okhttp3:okhttp:3.12.0'
    // ----------- Cenas do Workshop Natural----------------------------
    implementation group: 'com.google.apis', name: 'google-api-services-language', version: 'v1-rev388-1.22.0' exclude module: 'httpclient'
    implementation group: 'com.google.api-client', name: 'google-api-client-android', version: '1.22.0' exclude module: 'httpclient'
}
``` 


### strings.xml
```Java
    <string name="app_name">WorkShop_IPG</string>
    <string name="mykey">COLOCAR AQUI A CHAVE API (ver Powerpoint)</string>
    <string name="mURLimage">https://vision.googleapis.com/v1/images:annotate?key=</string>
``` 