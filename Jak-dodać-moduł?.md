1. Dodaj projekty typu "Class Library" do folderu "Modules"

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/43754817/6960a462-c97c-41e6-ae30-b5fd102f2963)

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/43754817/5b3fc470-d75d-46d2-890e-689c2b49446e)

**Uwaga! Należy pamiętać o zmianie folderu na SRC**

![image](![image](https://github.com/Lorn-Hukka/info-kiosk/assets/33185107/56f1fd1c-846a-47cc-8592-84123d2757c3))

Nasz wzór nazewnictwa dla modułów to InfoKiosk.Modules.NazwaModulu. Stosujemy tutaj PascalCase

Na przykład:

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/50033807/fcda24dc-d454-4c9d-9be8-d797df89a106)

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/43754817/af27b61f-90e6-4ad3-80d3-0b6e0733ac49)

2. Dodaj do pliku projektu informacje o użyciu WPFa, widnows target os oraz paczki

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/43754817/b9ece9cf-e0dc-4503-937c-619c6b5a76c7)

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/43754817/3ee24f9b-24c8-4ca8-8eea-4e52fafc9ae3)

```
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net7.0-windows</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
	<UseWPF>true</UseWPF>
  </PropertyGroup>

  <ItemGroup>
	<PackageReference Include="Prism.Core" Version="8.1.97" />
	<PackageReference Include="Prism.Wpf" Version="8.1.97" />
  </ItemGroup>

</Project>
```

3. Zmień nazwę Class1 na "<NazwaModulu>Module>" i zaimplementuj interfejs IModule

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/43754817/8b6980a5-83fa-41a0-affe-dcc89de8dd1b)

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/43754817/bd9db14c-0946-457a-87f1-d74c7249c7c7)

```
using Prism.Ioc;
using Prism.Regions;
using Prism.Modularity;
using InfoKiosk.NazwaModulu.Views;

namespace InfoKiosk.NazwaModulu
{
    public class NazwaModuluModule: IModule
    {
        public void OnInitialized(IContainerProvider containerProvider)
        {
        }

        public void RegisterTypes(IContainerRegistry containerRegistry)
        {
        }
    }
}
```

4. Dodaj widok

4.1 Dodaj folder "Views" w projekcie modułu

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/43754817/d2feceef-12d1-4e32-9339-1b65bfef93e1)

4.2 Dodaj UserControl w folderze "Views"

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/43754817/276f3dbe-12e3-49d8-9bf3-29fe4d72063d)

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/43754817/507b7887-439c-4460-9e8b-9faa6feb9558)

5. Dodaj ViewModel

5.1 Dodaj folder "ViewModels"

5.2 Dodaj klasę ViewModel 

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/43754817/63467289-421d-4797-bdaf-81272e7de408)

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/43754817/d32084f3-d204-4124-bc90-e36d4aab2d59)

6. "Zarejestruj" widok 

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/43754817/0f63ecd9-32ef-48cd-a225-dfa9b1dccfc2)

```
using Prism.Ioc;
using Prism.Regions;
using Prism.Modularity;
using InfoKiosk.NazwaModulu.Views;

namespace InfoKiosk.NazwaModulu
{
    public class NazwaModuluModule: IModule
    {
        public void OnInitialized(IContainerProvider containerProvider)
        {
            var regionManager = containerProvider.Resolve<IRegionManager>();
            regionManager.RegisterViewWithRegion("MainRegion", typeof(SampleView));
        }

        public void RegisterTypes(IContainerRegistry containerRegistry)
        {
        }
    }
}
```

7. Dodaj referencję do projektu modułu w projekcie "InfoKiosk.App"

7.1 Dependencies -> Add Project reference

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/43754817/8f908961-bdbb-40da-ba4b-88551739d120)

7.2 Zaznaczyć checkbox przy projekcie i OK

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/43754817/de6386fb-9496-41c0-a33c-f9dfc0c4c73f)

8. Zarejestruj moduł w App.xaml.cs

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/43754817/266af6bf-4e78-47bb-83e8-38338e22ab94)

9. Po włączeniu aplikacji 

![image](https://github.com/Lorn-Hukka/info-kiosk/assets/43754817/63fa13b6-5862-4606-a090-ab0abb62e67f)

dla 

SampleView.xaml

```
<UserControl x:Class="InfoKiosk.NazwaModulu.Views.SampleView"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" 
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008" 
             mc:Ignorable="d" 
             d:DesignHeight="450" d:DesignWidth="800">
    <TextBlock Text="{Binding Title}"/>
</UserControl>
```

SampleViewModel.cs

```
namespace InfoKiosk.NazwaModulu.ViewModels
{
    internal class SampleViewModel: BindableBase
    {
        public string Title => "Test1234! test";
    }
}
```
