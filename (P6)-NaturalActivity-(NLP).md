## Utilizar implementation da google para aceder ao Serviço Cognitivo
Neste exemplo, importamos as extensions e services da Google

```Java
import com.google.api.client.extensions.android.http.AndroidHttp;
import com.google.api.client.extensions.android.json.AndroidJsonFactory;
import com.google.api.services.language.v1.CloudNaturalLanguage;
import com.google.api.services.language.v1.CloudNaturalLanguageRequestInitializer;
import com.google.api.services.language.v1.model.AnnotateTextRequest;
import com.google.api.services.language.v1.model.AnnotateTextResponse;
import com.google.api.services.language.v1.model.Document;
import com.google.api.services.language.v1.model.Entity;
import com.google.api.services.language.v1.model.Features;
import com.google.api.services.language.v1.model.Sentiment;
```
## ENDPoint Serviço cognitivo Google cloud API
Utilizar import da implementação Google
```Java
import com.google.api.services.language.v1.model.Sentiment
```

## Basta depois instanciar um "CloudNaturalLanguage" indicando a chave API 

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

## Documento a enviar
```Java
   document = new Document();
   document.setType("PLAIN_TEXT");
   document.setLanguage("pt-PT");
```
## Features pedidas
```Java
   features = new Features();
   features.setExtractEntities(true);
   features.setExtractSyntax(true);
   features.setExtractDocumentSentiment(true);
```

### sendo a seguinte a mais evidente para  este exemplo
```Java
features.setExtractDocumentSentiment(true)
```

### Texto a enviar para o serviço cognitivo
```Java
 String text = docText.getText().toString().trim();
```

### Criar a request com documento e features pretendidas
```Java
 final AnnotateTextRequest request = new AnnotateTextRequest();
 request.setDocument(document);
 request.setFeatures(features);
```

## Executar a tarefa
```java
naturalLanguageService.documents().annotateText(request).execute()
```
## Receber resposta
```Java
if (response != null) {
                        Sentiment sent = response.getDocumentSentiment();
                        entityList.addAll(response.getEntities());
                        entityListAdapter.notifyDataSetChanged();
                        sentiment.setText("Score : " + sent.getScore() + " Magnitude : " + sent.getMagnitude());
                    }
```

## Task completa
```Java
            new AsyncTask<Object, Void, AnnotateTextResponse>() {
                @Override
                protected AnnotateTextResponse doInBackground(Object... params) {
                    AnnotateTextResponse response = null;
                    try {
                        response = naturalLanguageService.documents().annotateText(request).execute();

                    } catch (IOException e) {
                        e.printStackTrace();
                    }
                    return response;
                }

                @Override
                protected void onPostExecute(AnnotateTextResponse response) {
                    super.onPostExecute(response);
                    if (response != null) {
                        Sentiment sent = response.getDocumentSentiment();
                        entityList.addAll(response.getEntities());
                        entityListAdapter.notifyDataSetChanged();
                        sentiment.setText("Score : " + sent.getScore() + " Magnitude : " + sent.getMagnitude());
                    }
                }
            }.execute();
```

# Exemplo
![Screenshot_20190530-173328](https://user-images.githubusercontent.com/2634610/58648417-8caf1080-8301-11e9-8566-ea96996d9446.png)
