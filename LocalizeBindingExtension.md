LocalizeBindingExtension

# Definition

Namespace: Toolkit.Maui.Localization

Markup extension for implementing Binding that has support for working with localized string resources.

# Properties

| Property           | Description                                                         |
| ------------------ | ------------------------------------------------------------------- |
| Path               | Same as Binding Path                                                |
| Mode               | Same as Binding Mode, however, only BindingMode.OneWay is supported |
| Converter          | Same as Binding Converter                                           |
| ConverterParameter | Same as Binding ConverterParameter                                  |
| StringFormat       | Same as Binding StringFormat                                        |
| Source             | Same as Binding Source                                              |
| LocalizeFormat     | Localized version of StringFormat                                   |
| LocalizeOne        | Localized version of StringFormat, but for the singular case        |
| LocalizeZero       | Localized version of StringFormat, but for the zero case            |
| LocalizeValue      | Get the localized resource string for the current bound value       |

# Examples

```xaml
<ContentPage xmlns:i18n="clr-namespace:Toolkit.Maui.Localization;assembly=Toolkit.Maui.Localization">
    <VerticalStackLayout>
        <Button Text={i18n:LocalizeBinding Count,
                                           LocalizeFormat=BTN_CLICKED_N_TIMES,
                                           LocalizeOne=BTN_CLICKED_1_TIME,
                                           LocalizeZero=BTN_CLICK_ME}
                Clicked="OnCounterClicked" />
    </VerticalStackLayout>
</ContentPage>
```

```xaml
<ContentPage xmlns:i18n="clr-namespace:Toolkit.Maui.Localization;assembly=Toolkit.Maui.Localization">
    <VerticalStackLayout>
        <Label Text={i18n:LocalizeBinding, CurrentDateTime,
                                           LocalizeFormat=LBL_TODAY_IS" />
    </VerticalStackLayout>
</ContentPage>
```
