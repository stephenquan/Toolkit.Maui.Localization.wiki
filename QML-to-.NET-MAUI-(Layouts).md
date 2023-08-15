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