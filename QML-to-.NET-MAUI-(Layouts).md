# QML ColumnLayout to C# Grid

```qml
ColumnLayout {
    anchors.fill: parent
    Label { text: "Header" }
    Label { text: "Body"; Layout.fillHeight: true }
    Label { text: "Footer" }
}
```

```xaml
<!-- MainPage.xaml -->
<Grid RowDefinitions="Auto,*,Auto">
    <Label Text="Header"/>
    <Label Text="Body" Grid.Row="1"/>
    <Label Text="Footer" Grid.Row="2"/>
</Grid>
```

# QML ScrollView + ColumnLayout to C# ScrollView + VerticalStackLayout

```qml
ScrollView {
    anchors.fill: parent
    ColumnLayout {
         Label { text: "one" }
         Label { text: "two" }
         Label { text: "three" }
    }
}
```

```xaml
<!-- MainPage.xaml -->
<ScrollView>
    <VerticalStackLayout>
        <Label Text="one"/>
        <Label Text="two"/>
        <Label Text="three"/>
    </VerticalStackLayout>
</ScrollView>
```
