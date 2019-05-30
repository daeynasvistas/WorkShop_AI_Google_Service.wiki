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

Foi utilizado um RecycleView para a ActivityNatural. essa escolha originou a criação de um Adapter (Adapter/EntityListAdapter) e um ItemList.xml.
Esse escolha foi somente estética e não é obrigatória na implementação de serviços cognitivos na cloud.



| Command | Description |
| --- | --- |
| x:Name="Email" | para poder ser chamado no code-behind |
| Text="{Binding Email}" | Binding entre xaml e cs |
| Placeholder="Email" | para poder ser chamado no code-behind |
| Keyboard="Email" | teclado dispositivo |
  


