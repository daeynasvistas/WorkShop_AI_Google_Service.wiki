## Translate
Já dipomos da resposta do serviço cognitivo no textView. Mas todas as respostas são sempre em inglês. Não é possível receber LABEL em Português (ou configurar outra língua que a inglesa).

Resultado do onResponse do WIKI P3
```Java
 for (int i = 0; i < labels.length(); i++) {
      results = results +
      labels.getJSONObject(i).getString("description") +
      " (" + labels.getJSONObject(i).getString("score") + ") " +
      "\n";
      }

((TextView) findViewById(R.id.textView)).setText(results);
```

Para poder utilizar os LABEL em Portugues, podemos utilizar outro Serviço Cognitivo da Google cloud API.
## ENDPoint Serviço cognitivo Google cloud API

```Java
String requestURL = https://translation.googleapis.com/language/translate/v2?key= + API_KEY;
```
Para mais informações sobre este ENDpoint: [https://cloud.google.com/translate/](https://cloud.google.com/translate/)

Pretendemos enviar um JSON neste formato (conforme documentação)
Ver mais aqui: [https://cloud.google.com/translate/docs/translating-text](https://cloud.google.com/translate/docs/translating-text)

```JSON
{
  "q": "So let us begin anew--remembering on both sides that civility is not a
        sign of weakness, and sincerity is always subject to proof. Let us never
        negotiate out of fear. But let us never fear to negotiate.",
  "target": "de",
}
```

### no nosso caso:
```JSON
 {
  "source": "en",
  "target": "pt",
  "q": "Hello world",
  "q": "My name is Daniel"
 }
```
Para enviar múltiplos "querys" (não é necessário, mas é possível)
```Java
MultipartBody.Builder multipart = new MultipartBody.Builder()
       .setType(MultipartBody.FORM);
```


## translateTo
```Java
public void translateTo(View view) throws JSONException {
        String request = "https://translation.googleapis.com/language/translate/v2?key=Chave_API_KEY";
        String[] queries = ((TextView)findViewById(R.id.textView))
                .getText().toString().split("\n");

        MultipartBody.Builder multipart = new MultipartBody.Builder()
                .setType(MultipartBody.FORM);

         /*{
            'source': 'en',
            'target': 'pt',
            'q': 'Hello world',
            'q': 'My name is Daniel',
          }*/

    //    multipart.addFormDataPart("source","en");
        multipart.addFormDataPart("target","pt");
        for(String query:queries) {
            multipart.addFormDataPart("q",query);
        }

        RequestBody requestBody = multipart.build();

        Request requestAPI = new Request.Builder()
                .header("content-type", "application/json")
                .url(request)
                .post(requestBody)
                .build();

        OkHttpClient client = new OkHttpClient();
        client.newCall(requestAPI).enqueue(new Callback() {
            @Override
            public void onFailure(Call call, IOException e) {e.printStackTrace();}
            @Override
            public void onResponse(Call call, Response response) throws IOException {
                final String myReponse = response.body().string();// JSON da google API
                VisionActivity.this.runOnUiThread(new Runnable() {
                    @Override
                    public void run() {
                        // Access the translations array
                            /*
                            { "data": { "translations": [
                                {
                                    "translatedText": "...."
                                },
                                {
                                    "translatedText": "...."
                                },
                                  ...
                                ] } }*/
                        try {
                            JSONArray translations = new JSONObject(myReponse)
                                    .getJSONObject("data")
                                    .getJSONArray("translations");

                              String result = "";
                            for(int i=0;i<translations.length();i++) {
                                result += translations.getJSONObject(i)
                                        .getString("translatedText") + "\n";
                            }

                            ((TextView)findViewById(R.id.textView)).setText(result);  // mostra array Traduções

                        }
                        catch (Exception e) { e.printStackTrace();}
                    }
                });

            //.-..... onResponse
            }

        });


    }
```

# Exemplo
![Screenshot_20190530-140724](https://user-images.githubusercontent.com/2634610/58638166-0d631200-82ec-11e9-9b9b-f652b7998221.png)
