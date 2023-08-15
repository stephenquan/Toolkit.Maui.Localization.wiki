# QML ColumnLayout

```qml
ColumnLayout {
    anchors.fill: parent
    Label { text: "Header" }
    Label { text: "Body"; Layout.fillHeight: true }
    Label { text: "Footer" }
}
```

# C# Grid

```xaml
<!-- MainPage.xaml -->
<Grid RowDefinitions="Auto,*,Auto">
    <Label Text="Header"/>
    <Label Text="Body" Grid.Row="1"/>
    <Label Text="Footer" Grid.Row="2"/>
</Grid>
```

# QML ScrollView + ColumnLayout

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

# C# ScrollView + VerticalStackLayout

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