Nesta actividade pretendemos utilizar a câmara do dispositivo para obter uma foto. 

## Acesso à câmara
### AndroidManifest.xml (1)

inserir antes da TAG "application"
```xml
    <uses-feature android:name="android.hardware.camera" android:required="true" />
```

A maneira do Android  delegar acções para outros aplicativos é invocar um Intent que descreve o que pretende fazer. Este processo envolve três partes: A própria intenção, uma chamada para iniciar a Atividade externa e algum código para lidar com os dados da imagem quando retornar à sua atividade.

Aqui está uma função que invoca a intenção de capturar uma foto.
### VisionActivity (2)
```Java
    public final static int MY_REQUEST_CODE = 1;
    public void takePictureLabel(View view) {
        Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
        startActivityForResult(intent, MY_REQUEST_CODE);
    }
```