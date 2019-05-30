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
Preparar o request POST indicando ".header("content-type", "application/json")" e o textView onde pretendemos a resposta

```Java
        // Body da Request
        RequestBody body = RequestBody.create(MediaType.parse("application/json; charset=utf-8"), json);
        // Juntar tudo
        Request requestAPI = new Request.Builder()
                   .header("content-type", "application/json")
                   .url("https://vision.googleapis.com/v1/images:annotate?key=" + API_KEY)
                   .post(body)
                   .build();
        //onde pretendo colocar o resultado
        mTextViewResult = findViewById(R.id.textView);
        // novo HttpClient       
        OkHttpClient client = new OkHttpClient();
```

Neste momento já temos o envio preparado. Como boa prática, utilizamos "enqueue" para tratar do envio e callback num novo thread (ver mais sobre utilizar enqueue com okHTTP aqui: [https://www.vogella.com/tutorials/JavaLibrary-OkHttp/article.html](https://www.vogella.com/tutorials/JavaLibrary-OkHttp/article.html))

### newCall
```Java
           client.newCall(requestAPI).enqueue(new Callback() {
                @Override
                public void onFailure(Call call, IOException e) {
                    e.printStackTrace();
                }

 
```

### onResponse
```Java
               @Override
                public void onResponse(Call call, Response response) throws IOException {
                    if (response.isSuccessful()) {
                        final String myReponse = response.body().string();
```

### Já dispomos da resposta do serviço cognitivo na variável "myResponse"
Como estamos não estamos no main thread, devemos colocar a resposta no textView criando um novo runnable no thread do interface.

```Java
                        VisionActivity.this.runOnUiThread(new Runnable() {
                            @Override
                            public void run() {
                                try {
```

### A resposta do serviço cognitivo da Google vem neste formato:
Pode ver mais informações sobre isso aqui: [https://cloud.google.com/vision/docs/detecting-labels#vision-label-detection-protocol](https://cloud.google.com/vision/docs/detecting-labels#vision-label-detection-protocol)

```JSON
{
  "responses": [
    {
      "labelAnnotations": [
        {
          "mid": "/m/0bt9lr",
          "description": "dog",
          "score": 0.97346616
        },
        {
          "mid": "/m/09686",
          "description": "vertebrate",
          "score": 0.85700572
        },
        {
          "mid": "/m/01pm38",
          "description": "clumber spaniel",
          "score": 0.84881884
        },
        {
          "mid": "/m/04rky",
          "description": "mammal",
          "score": 0.847575
        },
        {
          "mid": "/m/02wbgd",
          "description": "english cocker spaniel",
          "score": 0.75829375
        }
      ]
    }
  ]
}
```

### Utilizar For..Loop para retirar os resultados e colocar os mesmo no TextView. 
```Java
.getJSONArray("responses")
.getJSONArray("labelAnnotations")
```
Obtemos a **descrição**
```Java
labels.getJSONObject(i).getString("description")
```
Obtemos o **score**
```Java
 labels.getJSONObject(i).getString("score")
```
Colocamos as respostas retiradas do JSON
```Java
 ((TextView) findViewById(R.id.textView)).setText(results);
```

### Tratamento onResponse

```Java
  @Override
                public void onResponse(Call call, Response response) throws IOException {
                    if (response.isSuccessful()) {
                        final String myReponse = response.body().string();
                        VisionActivity.this.runOnUiThread(new Runnable() {
                            @Override
                            public void run() {
                                try {
                                    JSONArray labels = new JSONObject(myReponse)
                                            .getJSONArray("responses")
                                            .getJSONObject(0)
                                            .getJSONArray("labelAnnotations");

                                    String results = "";

                                    for (int i = 0; i < labels.length(); i++) {
                                        results = results +
                                                labels.getJSONObject(i).getString("description") +
                                                " (" + labels.getJSONObject(i).getString("score") + ") " +
                                                "\n";
                                    }

                                    ((TextView) findViewById(R.id.textView)).setText(results);
                                } catch (Exception e) {
                                    e.printStackTrace();
                                }
                            }
                        });

                    } // if statment
                }

            });


        } catch (Exception e) {
            e.printStackTrace();
        }
    }
```

![Screenshot_20190530-140155](https://user-images.githubusercontent.com/2634610/58634624-a17cab80-82e3-11e9-9bf5-e6a17593895c.png | width=100)

