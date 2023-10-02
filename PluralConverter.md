The `PluralConverter` is a multi-value converter for a `MultiBinding` that contains a `Binding` to a value and up to 3 strings provide by `LocalizeBinding`. Depending on the value given, one of the strings will be used.

# Examples

```xaml
<ContentPage xmlns:i18n="clr-namespace:Toolkit.Maui.Localization;assembly=Toolkit.Maui.Localization">
    <ContentPage.Resources>
        <ResourceDictionary>
            <i18n:StringFormatConverter x:Key="StringFormatConverter"/>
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
