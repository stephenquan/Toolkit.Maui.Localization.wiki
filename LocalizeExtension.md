LocalizeExtension

# Definition

Namespace: Toolkit.Maui.Localization

Markup extension for working with localized string resources.

# Properties

| Property           | Description                  |
| ------------------ | ---------------------------- |
| Path               | Name of string resource      |
| StringResource     | String resource type         |

# Examples

```xaml
<ContentPage xmlns:resx="clr-namespace:MySampleApp.Resource.Strings"
             xmlns:i18n="clr-namespace:Toolkit.Maui.Localization;assembly=Toolkit.Maui.Localization">
    <VerticalStackLayout>
        <Label Text="{i18n:Localize LBL_HELLO,
                                    StringResource={x:Type resx:AppStrings}}" />
    </VerticalStackLayout>
</ContentPage>
```

```xaml
<ContentPage xmlns:resx="clr-namespace:MySampleApp.Resource.Strings"
             xmlns:i18n="clr-namespace:Toolkit.Maui.Localization;assembly=Toolkit.Maui.Localization">
    <VerticalStackLayout>
        <Label Text="{i18n:Localize LBL_WELCOME}" />
    </VerticalStackLayout>
</ContentPage>
```
