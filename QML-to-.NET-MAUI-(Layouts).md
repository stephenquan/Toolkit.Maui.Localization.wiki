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

***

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

***

# QML TicTacToe Board

```qml
Frame {
    Item {
        implicitWidth: 300
        implicitHeight: 300
        Rectangle {
            x: 100; y: 0; width: 10; height: 300
        }
        Rectangle {
            x: 200; y: 0; width: 10; height: 300
        }
        Rectangle {
            x: 0; y: 100; width: 300; height: 10
        }
        Rectangle {
            x: 0; y: 200; width: 300; height: 10
        }
    }
}
```

# C# TicTacToe Board

```xaml
<!-- MainPage.xaml -->
<Frame>
    <AbsoluteLayout>
        <Rectangle AbsoluteLayout.LayoutFlags="All"
                   AbsoluteLayout.LayoutBounds="0.333,0.5,0.01,1"
                   BackgroundColor="White"/>
        <Rectangle AbsoluteLayout.LayoutFlags="All"
                   AbsoluteLayout.LayoutBounds="0.667,0.5,0.01,1"
                   BackgroundColor="White"/>
        <Rectangle AbsoluteLayout.LayoutFlags="All"
                   AbsoluteLayout.LayoutBounds="0.5,0.333,1,0.01"
                   BackgroundColor="White"/>
        <Rectangle AbsoluteLayout.LayoutFlags="All"
                   AbsoluteLayout.LayoutBounds="0.5,0.667,1,0.01"
                   BackgroundColor="White"/>
    </AbsoluteLayout>
</Frame>
```