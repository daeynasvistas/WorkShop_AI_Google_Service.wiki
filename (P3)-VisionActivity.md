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

Como a simples tarefa de tirar uma foto não é o pretendido pela aplicação, queremos obter a imagem de volta do aplicativo de câmera e fazer algo com ela.

O aplicativo Android Camera codifica a foto no retorno Intent entregue a onActivityResult() como um Bitmap , com o nome "data". O código a seguir recupera essa imagem e a exibe num ImageView. (Aparece a substituir o logo IPG)

E como pretendemos enviar a imagem recebida para o serviço cognitivo da Google, convertemos a mesma numa String em Base64.
Ainda verificamos se o nosso switch indica que o utilizador pretende utilizar o Serviço de OCR ou não.

Caso OCR seja o pretendido, enviamos a imagem em Base64 para o método **"ocrObjects(base64Data);"** caso contrário para o método **"recognizeObjects(base64Data);"**

### VisionActivity (3)
```Java
    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        if (requestCode == MY_REQUEST_CODE && resultCode == RESULT_OK) {
            Bitmap picture = (Bitmap) data.getExtras().get("data");
            ByteArrayOutputStream byteStream = new ByteArrayOutputStream();
            picture.compress(Bitmap.CompressFormat.JPEG, 90, byteStream);
            ((ImageView) findViewById(R.id.previewImage)).setImageBitmap(picture);

            String base64Data = Base64.encodeToString(byteStream.toByteArray(), Base64.URL_SAFE);

            boolean ocr = ((Switch) findViewById(R.id.switchOCR)).isChecked();
            if(ocr) {ocrObjects(base64Data);}
            else    {recognizeObjects(base64Data);}

        }
    }
```

# recognizeObjects(String base64Data)

## ENDPoint Serviço cognitivo Google cloud API

```Java
String requestURL = https://vision.googleapis.com/v1/images:annotate?key= + API_KEY;
```
Para mais informações sobre este ENDpoint: [https://cloud.google.com/vision/docs/detecting-labels](https://cloud.google.com/vision/docs/detecting-labels)

Pretendemos enviar um JSON neste formato (conforme documentação)
```JSON
{
  "requests": [
    {
      "image": {
        "content": "/9j/7QBEUGhvdG9zaG9...base64-encoded-image-content...fXNWzvDEeYxxxzj/Coa6Bax//Z"
      },
      "features": [
        {
          "type": "LABEL_DETECTION"
        }
      ]
    }
  ]
}
```

Embora seja possível codificar manualmente o documento JSON, criá-lo de forma programática é menos propenso a erros. O código a seguir mostra como fazê-lo usando as classes JSONObject e JSONArray:

```Java
         //"features": [
            JSONObject feature = new JSONObject();
            feature.put("type", "LABEL_DETECTION");
            JSONArray features = new JSONArray();
            features.put(feature);
         //"image"
            JSONObject imageContent = new JSONObject();
         //"content"
            imageContent.put("content", base64Data);

         // "requests": [
            JSONObject request = new JSONObject();
            request.put("image", imageContent);
            request.put("features", features);
            JSONArray requests = new JSONArray();
            requests.put(request);

         // fábrica de JSON para envio
            JSONObject postData = new JSONObject();
            postData.put("requests", requests);

         String json = postData.toString();
```
