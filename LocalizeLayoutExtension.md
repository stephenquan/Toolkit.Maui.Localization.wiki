LocalizeLayoutExtension

# Definition

Namespace: Toolkit.Maui.Localization

Markup extension for reacting to changes in the current culture text direction.

# Properties

| Property           | Description                             |
| ------------------ | --------------------------------------- |
| Mode               | IsRightToLeft, FlowDirection, RotationY |

# Examples

```xaml
<ContentPage xmlns:i18n="clr-namespace:Toolkit.Maui.Localization;assembly=Toolkit.Maui.Localization"
             FlowDirection="{i18n:LocalizeLayout FlowDirection}">
    <VerticalStackLayout>
        <Label Text="{i18n:Localize LBL_HELLO,
                                    StringResource={x:Type resx:AppStrings}}" />
    </VerticalStackLayout>
</ContentPage>
```

```xaml
<ContentPage xmlns:i18n="clr-namespace:Toolkit.Maui.Localization;assembly=Toolkit.Maui.Localization"
             FlowDirection="{i18n:LocalizeLayout FlowDirection}" >
    <VerticalStackLayout>
            <Image Source="dotnet_bot.png"
                   RotationY="{i18n:LocalizeLayout RotationY}" />
    </VerticalStackLayout>
</ContentPage>
```
