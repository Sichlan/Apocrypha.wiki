1. Create View and ViewModel
1. Add DataTemplates to App.xaml:
    ```xaml
    <DataTemplate DataType="{x:Type viewModels:VIEWMODEL}">
        <views:VIEW />
    </DataTemplate>
    ```
1. Add page type as enumeration value to ViewType (ViewType.cs)
1. Add ViewModel as transient service to AddViewModelsHostBuilderExtensions in region ViewModels:
    ```c#
    services.AddTransient<VIEWMODEL>();
    ```
1. Add creation delegate to AddViewModelsHostBuilderExtensions in region Delegates:
    ```c#
    services.AddSingleton<CreateViewModel<VIEWMODEL>>(s => s.GetRequiredService<VIEWMODEL>);
    ```
1. Add creation delegate and entry for the enum value to ApocryphaViewModelFactory
1. MENU ONLY - Add menu button for the new page in NavigationBar.xaml:
    ```xaml
    <RadioButton
        IsChecked="{Binding CurrentViewModel, Converter={StaticResource EqualValueToParameterConverter}, ConverterParameter={x:Type viewModels:VIEWMODEL}, Mode=OneWay}"
        Command="{Binding UpdateCurrentViewModelCommand}"
        CommandParameter="{x:Static navigators:ViewType.VIEWMODELENUM}">
        <StackPanel Orientation="Horizontal">
            <ContentControl Template="{StaticResource PAGEICON}" Width="20" Height="20"
                VerticalAlignment="Center" Foreground="{StaticResource BrushForeground1}"/>
            <TextBlock Text="{x:Static res:Localization.PAGENAMERESOURCE}" Margin="10 0 0 0"
                Visibility="{Binding MenuExpanded, Converter={StaticResource BoolToVisibilityConverter}, Mode=OneWay}"
                VerticalAlignment="Center" />
        </StackPanel>
    </RadioButton>
    ```