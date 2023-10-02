StringFormatConverter IMultiValueConverter

# Definition

Namespace: Toolkit.Maui.Localization

The `StringFormatConverter` is a multi-value converter for a `MultiBinding` where the localize string format is supplied at the end of the `MultiBinding`. The `StringFormatConverter` will use that string format and apply using values from the other bindings as input parameters.

# Examples

```xaml
<ContentPage xmlns:i18n="clr-namespace:Toolkit.Maui.Localization;assembly=Toolkit.Maui.Localization">
    <ContentPage.Resources>
        <ResourceDictionary>
            <i18n:StringFormatConverter x:Key="StringFormatConverter"/>
        </ResourceDictionary>
    </ContentPage.Resources>
    <VerticalStackLayout>
        <!-- OneDollar == (decimal) 1.0m -->
        <!-- ExchangeRate == (decimal) // conversion from 1 USD to current currency, e.g. 1 USD is 0.82 Pound sterling -->
        <!-- LBL_EXCHANGE_RATE == (string) "{0:0.00} USD is {1:C}" -->
        <Label Text="{MultiBinding
                          {Binding OneDollar},
                          {Binding ExchangeRate},
                          {i18n:Localize LBL_EXCHANGE_RATE},
                          Converter={x:StaticResource StringFormatConverter}}" />
    </VerticalStackLayout>
</ContentPage>
```
