Some general guidelines to follow when contributing to the XAML-files.

* When using colors, define them in the `Themes\Colors.xaml`-file. You'll find some useful definitions there (like the UGent-colors)
* Use the Hydra*-styles for controls (defined in the `Themes\Controls.xaml`-file) to get the default style.
* Use `x:Bind` instead of `Binding` when possible, as it allows compile-time checks and optimizations.
* Don't forget
```XAML
<prismMvvm:SessionStateAwarePage
    ...
    xmlns:prismMvvm="using:Prism.Windows.Mvvm"
    prismMvvm:ViewModelLocator.AutoWireViewModel="True">
```
to ensure the viewmodel is injected by Prism.