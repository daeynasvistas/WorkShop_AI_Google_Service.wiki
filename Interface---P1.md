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



Alterar Aspecto da View, colocando Dentro do StackLayout, duas Entry (Escolher da toolbox, arastar)
Arastar da toolbox um button para fora da stackLayout

![1](https://user-images.githubusercontent.com/32745683/51057394-63eddf00-15dd-11e9-9972-e83942e7cd02.PNG)

Arastar controlo Image e alterar as propriedades. Enviar a imagem para o projecto Android (em Resource -> Drawable)

![xamarin--2019-jan-10-015](https://user-images.githubusercontent.com/2634610/51051516-e2418580-15cb-11e9-8365-9eac358b85d5.jpg)

#### LoginPage.xaml (1)
```xaml
    <ContentPage.Content>
        <StackLayout Orientation="Vertical" Padding="30" Spacing="40">
            <Image HorizontalOptions="Center" WidthRequest="120" Source="IPG_M.jpg" />
            <StackLayout Orientation="Vertical" Spacing="10">
                <Entry x:Name="Email" Text="{Binding Email}" Placeholder="Email" Keyboard="Email"/>
                <Entry x:Name="Password" Text="{Binding Password}" Placeholder="Password" IsPassword="True"/>
            </StackLayout>
            <Button Command="{Binding LoginCommand}" Text="Login"/>, 
        </StackLayout>
    </ContentPage.Content>
```

| Command | Description |
| --- | --- |
| x:Name="Email" | para poder ser chamado no code-behind |
| Text="{Binding Email}" | Binding entre xaml e cs |
| Placeholder="Email" | para poder ser chamado no code-behind |
| Keyboard="Email" | teclado dispositivo |
  


### LoginPage.cs  (2)
Alterar LoginPage.cs para poder controlar o focus
```c#
    InitializeComponent ();
    Email.Completed += (object sender, EventArgs e) =>
       {
       Password.Focus();
       };
    Password.Completed += (object sender, EventArgs e) =>
       {
        // do the magic
       };
```

Alterar a MainPage para a nossa nova LoginPage
