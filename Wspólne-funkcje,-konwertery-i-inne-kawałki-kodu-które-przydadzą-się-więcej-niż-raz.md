# Lista funkcjonalności dostępnych w InfoKiosk.Modules.Common

Aby korzystać z tych bibliotek należy dodać referencje do projektu

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/33185107/d021ce4b-8191-430f-9133-03a4cb7d0cac)

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/33185107/199191b8-79fc-43de-b0d1-840409b49d52)

## Konwertery:

* `TextToQrCodeConverter` - Pozwala on na konwersje Stringa do kodu QR jako BitmapSource więc można bezpośrednio wyświetlić to w WPF

W NazwaModuluView.xaml w deklaracji naszego UserControl należy dodać 

`xmlns:converters="clr-namespace:InfoKiosk.Modules.Common.Converters;assembly=InfoKiosk.Modules.Common"` 

Następnie należy stworzyć lub dodać do istniejącego UserControl.Resources

```
<UserControl.Resources>
    <converters:TextToQrCodeConverter x:Key="TextToQrCodeConverter" />
</UserControl.Resources>
```

Na koniec żeby zmienić string na kod QR należy dodać przykładowo 

`<Image Source="{Binding GitHub, Converter={StaticResource TextToQrCodeConverter}}" Width="400"/>`

***
