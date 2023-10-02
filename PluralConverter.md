PluralConverter IMultiValueConverter

# Definition

Namespace: Toolkit.Maui.Localization

The `PluralConverter` is a multi-value converter for a `MultiBinding` that contains multiple `Binding` to your values. The last three (3) values must contain localized resource strings provided by `LocalizeBinding` for the plural, singular, and zero cases. Depending on the first binding value given, one of the three (3) localized resource strings will be used. All of the `Binding` values will be passed into the localize resource strings as parameters.

If the caller only has one `Binding` value for the `MultiBinding` (e.g. `Count`) consider replacing `MultiBinding` with `LocalizeBinding` which also supports binding to the value with flexible plural support.

# Examples

```xaml
<ContentPage xmlns:i18n="clr-namespace:Toolkit.Maui.Localization;assembly=Toolkit.Maui.Localization">
    <ContentPage.Resources>
        <ResourceDictionary>
            <i18n:PluralConverter x:Key="PluralConverter"/>
        </ResourceDictionary>
    </ContentPage.Resources>
    <VerticalStackLayout>
        <Button Text="{MultiBinding
                          {Binding Count},
                          {i18n:Localize BTN_CLICKED_N_TIMES},
                          {i18n:Localize BTN_CLICKED_1_TIME},
                          {i18n:Localize BTN_CLICK_ME},
                          Converter={x:StaticResource PluralConverter}}"
                Clicked="OnCounterClicked" />
    </VerticalStackLayout>
</ContentPage>
```
