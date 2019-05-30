### No método anterior, a aplicação indicava o que VIA, este método permite LER o que se encontra na imagem.
Nada mais simples que alterar o tipo de serviço cognitivo. O método é basicamente o mesmo.

```java
feature.put("type", "LABEL_DETECTION");
```
Para:
```Java
feature.put("type", "TEXT_DETECTION");
```
## Features disponíveis em Computer Vision
![C1](https://user-images.githubusercontent.com/2634610/58637112-b1978980-82e9-11e9-9a0f-6bc11990dbc2.PNG)

mais info aqui: [https://cloud.google.com/vision/docs/features](https://cloud.google.com/vision/docs/features)

Na aplicação de exemplo, no intent da câmara, se o switch estiver TRUE, o seguinte método é executado
## Para enviar uma imagem e receber em resposta o texto (OCR)

# Exemplo
![street_sign_in_chinese_188219](https://user-images.githubusercontent.com/2634610/58637888-6ed6b100-82eb-11e9-880b-f8669ac9148c.jpg)

![Screenshot_20190530-145823](https://user-images.githubusercontent.com/2634610/58638047-cb39d080-82eb-11e9-841b-49cbfea2138d.png)
![Screenshot_20190530-145835](https://user-images.githubusercontent.com/2634610/58638049-cb39d080-82eb-11e9-9813-65a99ebaf7db.png)

# ocrObjects(String base64Data)
```java
 private void ocrObjects(String base64Data) {
 String requestURL = getResources().getString(R.string.mURLimage) + API_KEY;
        try {

            //"features": [
            JSONObject feature = new JSONObject();
            feature.put("type", "TEXT_DETECTION");
            JSONArray features = new JSONArray();
            features.put(feature);
            JSONObject imageContent = new JSONObject();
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

            RequestBody body = RequestBody.create(
                    MediaType.parse("application/json; charset=utf-8"), json);


            Request requestAPI = new Request.Builder()
                    .header("content-type", "application/json")
                    .url("https://vision.googleapis.com/v1/images:annotate?key=" + API_KEY)
                    .post(body)
                    .build();


            mTextViewResult = findViewById(R.id.textView);
            OkHttpClient client = new OkHttpClient();

            client.newCall(requestAPI).enqueue(new Callback() {
                @Override
                public void onFailure(Call call, IOException e) {
                    e.printStackTrace();
                }

                @Override
                public void onResponse(Call call, Response response) throws IOException {
                    if (response.isSuccessful()) {
                        final String myReponse = response.body().string();
                        VisionActivity.this.runOnUiThread(new Runnable() {
                            @Override
                            public void run() {
                                try {
                                    // ver JSON mais fácil-> http://jsonviewer.stack.hu/
                                    JSONArray labels = new JSONObject(myReponse)
                                            .getJSONArray("responses")
                                            .getJSONObject(0)
                                            .getJSONArray("textAnnotations");

                                    String results = "";
                                    results = results +
                                            labels.getJSONObject(0).getString("description") +
                                            "\n";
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
