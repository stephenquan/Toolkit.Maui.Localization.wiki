# QML ListModel -> C# ObservableCollection

```qml
// MyApp.qml
ListModel { 
    id: people
    ListElement { gname: "Bill"; sname: "Gates" }
    ListElement { gname: "Jeff"; sname: "Bezos" } 
} 
```

```c#
// Person.cs - without CommunityToolkit
public class Person : INotifyPropertyChanged
{
    private string _gName;
    public string GName
    {
        get => _gName;
        set
        {
            if (_gName == value) return;
            _gName = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(GName));
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(FullName));
        }
    }

    private string _sName;
    public string SName
    {
        get => _sName;
        set
        {
            if (_sName == value) return;
            _sName = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(SName));
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(FullName));
        }
    }

    public string FullName
    {
        get => GName + " " + SName;
    }

    public event PropertyChangedEventHandler PropertyChanged;
}
```

```c#
// Person.cs - with CommmunityToolkit
public partial class Person : ObservableObject 
{ 
    [ObservableProperty]
    [NotifyPropertyChangedFor(nameof(FullName))]
    private string _gName;
 
    [ObservableProperty]
    [NotifyPropertyChangedFor(nameof(FullName))]
    private string _sName; 

    public string FullName => _gName + " " + _sName;
}
```

```c#
// MainViewModel.cs 
public partial class MainViewModel : ObservableObject 
{
    ObservableCollection<Person> People = new ObservableCollection<Person>{ 
        new Person() { GName="Bill", SName="Gates" }, 
        new Person() { GName="Jeff", SName="Bezos" } 
     } 
} 
```

***

# QML ColumnLayout -> C# Grid

***

# QML ListView -> C# ListView

```qml
// MyApp.qml 
ListView {
    model: people
    delegate: Label { text: gname }
} 
```

```xaml
<!-- MainView.xaml -->
<ListView ItemSource="{Binding People}"> 
    <ListView.ItemTemplate> 
        <DataTemplate>
            <ViewCell>
                <Label Text="{Binding GName}"/>
            </ViewCell>
        </DataTemplate>
    </ListView.ItemTemplate>
</ListView> 
```

***

# QML Flow + Repeater -> C# FlexLayout + BindableLayout

```qml
// MyApp.qml
Flow {
    Repeater {
        model: people
        Label { text: gname }
    }
} 
```

```xaml
<!-- MainView.xaml -->
<FlexLayout Wrap="Wrap" BindableLayout.ItemsSource="{Binding People}"> 
    <BindableLayout.ItemTemplate> 
        <DataTemplate> 
             <Label Text="{Binding GName}"> 
        </DataTemplate> 
    </BindableLayout.ItemTemplate> 
</FlexLayout> 
```