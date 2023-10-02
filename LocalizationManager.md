LocalizationManager singleton

# Definition

Main singleton with properties, methods, and events for localization.

# Properties

| Property          | Description 
| ----------------- | ----------------------------------------------------- |
| Culture           | Gets or sets the culture used by the resource manager |
| IsRightToLeft     | Gets the current writing system text direction        |
| SetCultureCommand | ICommand version of SetCulture                        |

# Methods

| Method     | Description                               |
| ---------- | ----------------------------------------- |
| SetCulture | Sets culture used by the resource manager |

# Events

| Event           | Description                                |
| --------------- | ------------------------------------------ |
| PropertyChanged | Notify clients that a property has changed |
| CultureChanged  | Notify clients that culture has changed    |

# Examples

```c#
// Obtain LocalizationManager with constructor injection
public class MainViewModel
{
    public LocalizationManager LM { get; }
    public MainViewModel(Localization LM)
    {
        this.LM = LM;
    }
}
```

```c#
// Obtain LocalizationManager with App.Current class extension
public class MainViewModel
{
    public LocalizationManager LM { get; }
    public MainViewModel()
    {
        this.LM = App.Current.GetLocalizationManager();
    }
}
```

# Remarks

The LocalizationManager singleton is used by clients to view or manage
the current culture of their application.
