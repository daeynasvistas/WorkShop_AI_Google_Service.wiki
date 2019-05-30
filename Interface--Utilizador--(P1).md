# WorkShop Serviços Cognitivos - Parte prática  (@IPG)

# Interface
Esa app de demonstração dispõe de 3 atividades, MainActivity, VisionActivity e NaturalActivity. Cada actividade dispõe de um interface de utilizador. Sendo que a MainActivity dispõe somente dois "button" para aceder as actividades de exemplo.

Para aceder a essas Atividades, retirar os comentários nos "Intents"

#### MainActivity (1)
```Java
    public void openImageActivity(View view)
    {
     //   Intent intent = new Intent(MainActivity.this, VisionActivity.class);
     //   startActivity(intent);
     Toast.makeText(MainActivity.this, "Great success! tens isso OK.", Toast.LENGTH_LONG).show();
    }
    public void openNaturalActivity(View view)
    {
      //  Intent intent = new Intent(MainActivity.this, NaturalActivity.class);
      //  startActivity(intent);
      Toast.makeText(MainActivity.this, "Great success! tens isso OK.", Toast.LENGTH_LONG).show();
    }
```

Alterar para:
```Java
    public void openImageActivity(View view)
    {
      Intent intent = new Intent(MainActivity.this, VisionActivity.class);
      startActivity(intent);
     //   Toast.makeText(MainActivity.this, "Great success! tens isso OK.", Toast.LENGTH_LONG).show();
    }
    public void openNaturalActivity(View view)
    {
      Intent intent = new Intent(MainActivity.this, NaturalActivity.class);
      startActivity(intent);
     //  Toast.makeText(MainActivity.this, "Great success! tens isso OK.", Toast.LENGTH_LONG).show();
    }
```
MainActivity, VisionActivity e NaturalActivity

![a1](https://user-images.githubusercontent.com/2634610/58620824-ee4e8b00-82bf-11e9-9516-86d60e26c042.PNG)
![a3](https://user-images.githubusercontent.com/2634610/58620827-ee4e8b00-82bf-11e9-9bcf-d292ab10a38b.PNG)
![a2](https://user-images.githubusercontent.com/2634610/58620826-ee4e8b00-82bf-11e9-92d2-49c7fbeebace.PNG)

## activity_vision.xml
Para visualizar o "preview" da imagem que irá ser enviada para o serviço cognitivo da Google, foi colocado um simples **ImageView ** (previewImage) no interface **activity_vision.xml** . Por omissão, é visualizado o logo do IPG.

A mesma interface de utilizador dispõe de um "button" (PORTUGUES) para fazer a tradução do texto que irá ser colocado no **textView ** (a resposta do serviço cognitivo). Dispõe igualmente de outro "Button" (FOTO) para utilizar a câmara do dispositivo e ainda um **Switch **que permite indicar à aplicação se pretendemos receber o resultado OCR da imagem (ou não).

![b1](https://user-images.githubusercontent.com/2634610/58621843-2eaf0880-82c2-11e9-8cb7-75f7db552548.PNG)

## activity_natural.xml
Foi utilizado um **RecycleView ** para a **ActivityNatural** . essa escolha originou a criação de um **Adapter** (Adapter/EntityListAdapter) e um ItemList.xml.
Esse escolha foi somente estética e não é obrigatória na implementação de serviços cognitivos na cloud.

O texto (por omissão) a analisar foi colocado no ficheiro String.xml. E os resultados da analise de sentimentos são apresentados no recycleview e no textview (sentiment)

O "Button" (ANALIZE) permitirá enviar o texto para o serviço cognitivo.
![b2](https://user-images.githubusercontent.com/2634610/58622185-f1974600-82c2-11e9-8587-bbe420138bde.PNG)
