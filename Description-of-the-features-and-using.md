Here is an example of using the component. 
There is a class to edit (ShowInView attribute is required to mark edited property):

```c#
public class TestPresenter : NotificationObject
{
	[ShowInView]
	public string Text { get; set; }

	[ShowInView]
	public int Int { get; set; }

	[ShowInView]
	public string IP { get; set; }

	public TestPresenter()
	{
		Text = "text";
		Int = 100;
		IP = "127.0.0.1";
	}
}
```

Let’s create UserControl to edit this class. Put the class instance as DataContext into the constructor:

```c#
public partial class TestPresenterView : UserControl
{
	public TestPresenterView(TestPresenter presenter)
	{
		InitializeComponent();

		DataContext = presenter;
	}
}
```

XAML has this code:

```xml
<UserControl ...>
    <UserControl.Resources>
        <Style x:Key="LabelStyle">
            <Setter Property="TextBlock.VerticalAlignment" Value="Center"/>
            <Setter Property="TextBlock.FontWeight" Value="Bold"/>
            <Setter Property="TextBlock.Margin" Value="5,5,5,5"/>
        </Style>

        <Style x:Key="ElementStyle">
            <Setter Property="Control.VerticalAlignment" Value="Center"/>
            <Setter Property="Control.Margin" Value="20,0,10,0"/>
        </Style>
    </UserControl.Resources>

    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
        </Grid.RowDefinitions>

        <TextBlock Text="TestPresenter/Test" Style="{StaticResource LabelStyle}"/>
        <TextBox Text="{Binding Text}" Style="{StaticResource ElementStyle}" Grid.Row="1"/>

        <TextBlock Text="TestPresenter/Int" Style="{StaticResource LabelStyle}" Grid.Row="2"/>
        <TextBox Text="{Binding Int}" Style="{StaticResource ElementStyle}" Grid.Row="3"/>

        <TextBlock Text="TestPresenter/IP" Style="{StaticResource LabelStyle}" Grid.Row="4"/>
        <TextBox Text="{Binding IP}" Style="{StaticResource ElementStyle}" Grid.Row="5"/>
    </Grid>
</UserControl>
```

Picture 1 shows the form’s view.

![Picture 1](http://download-codeplex.sec.s-msft.com/Download?ProjectName=objecteditor&DownloadId=894198)

Picture 1.


You need to create a control to each property and use Binding. It takes long time even for a small class with simple same type properties.
Object Editor can simplify this process. XAML has this code with using Object Editor:

```xml
<UserControl ...>
    <ObjectEditor:ObjectEditor Value="{Binding}" IsReadOnly="False"/>
</UserControl>
```

Picture 2 shows the form’s view with default data template.

![Picture 2](http://download-codeplex.sec.s-msft.com/Download?ProjectName=objecteditor&DownloadId=894201)

Picture 2.

Object Editor can significantly simplify work with class which contains both simple and complex properties like lists, collections, classes etc.

Enum properties require special consideration. You need to create a special class to edit enum and flag properties. This class must contain all available values and creates a new flag after changing. There is an extra component Enum Editor to edit enum and flag properties.
For example, there is a class to edit:

```c#
public enum MyEnum
{
	Enum1,
	Enum2
}

[Flags]
public enum MyFlags
{
	FlagNone = 0,
	Flag1 = 1,
	Flag2 = 1 << 1
}

public class TestPresenter : NotificationObject
{
	[ShowInView]
	public MyEnum EditEnum { get; set; }

	[ShowInView]
	public MyFlags EditFlag { get; set; }

	public TestPresenter()
	{
	}
}
```

XAML has this code:

```xml
<UserControl ...>
    <ObjectEditor:ObjectEditor Value="{Binding}" IsReadOnly="False"/>
</UserControl>
```

The form view with enum и flag properties is in picture 3 and 4 accordingly.

![Picture 3](http://download-codeplex.sec.s-msft.com/Download?ProjectName=objecteditor&DownloadId=894203)

Picture 3.

![Picture 4](http://download-codeplex.sec.s-msft.com/Download?ProjectName=objecteditor&DownloadId=894204)

Picture 4.

Enum Editor generates available values as a list and manages changing of the value to create a new flag. If you choose MyFlags/FlagNone the current value automatically changes and value MyFlags/Flag1 unchecks (Picture 5).

![Picture 5](http://download-codeplex.sec.s-msft.com/Download?ProjectName=objecteditor&DownloadId=894205)

Picture 5.

The short list of Object Editor properties is as follows:

object Value – edited object.
ObservableCollection<BaseValue> Items – list of object properties.
List<string> ShowAttributes – list of edited attributes. It contains ShowInView by default.
bool IsReadOnly – read only flag (for read only templates).



## Templates

You can set your templates for both simple types and user classes.
For example, you have the class:

```c#
public class TestPresenter : NotificationObject
{
	[ShowInView]
	public string Name { get; set; }

	[ShowInView]
	public BitmapImage Pixmap { get { return @"D:\test.png"; } }

	public TestPresenter()
	{ 
		Name = "Test Name";
		Pixmap = new BitmapImage();
		Pixmap.BeginInit();
		Pixmap.UriSource = new Uri(@"D:\test.png");
		Pixmap.EndInit();
	}
}
```

XAML has the code:

```xml
<UserControl ...>
    <ObjectEditor:ObjectEditor Value="{Binding}" IsReadOnly="False"/>
</UserControl>
```

Picture 6 shows the form’s view.

![Picture 6](http://download-codeplex.sec.s-msft.com/Download?ProjectName=objecteditor&DownloadId=894206)

Picture 6.

Set a user template instead of the Default template. The changed XAML has the code:

```xml
<UserControl ...>
    <UserControl.Resources>
        <DataTemplate x:Key="BitmapImage">
            <Image Source="{Binding Value}" Width="100"/>
        </DataTemplate>
    </UserControl.Resources>

    <ObjectEditor:ObjectEditor Value="{Binding}" Templates="BitmapImage" IsReadOnly="False"/>
</UserControl>
```

Picture 7 shows the form’s view with the changes.

![Picture 7](http://download-codeplex.sec.s-msft.com/Download?ProjectName=objecteditor&DownloadId=894207)

Picture 7.

If you want to define template for any data type you need to add DataTemplate and set the name of type as a key (or name of type + ReadOnly for the read-only mode). Then you need to add this key to Templates property of the Object Editor, this way you will save time on useless datatemplate search (FindResource).

There is a way to avoid using Templates property – you can define templates in the Object Editor resources:

```xml
<UserControl ...>
    <ObjectEditor:ObjectEditor Value="{Binding}" IsReadOnly="False">
        <ObjectEditor:ObjectEditor.Resources>
            <DataTemplate x:Key="BitmapImage">
                <Image Source="{Binding Value}" Width="100"/>
            </DataTemplate>
        </ObjectEditor:ObjectEditor.Resources>
    </ObjectEditor:ObjectEditor>
</UserControl>
```

This way was chosen to strictly separate editable and read-only templates and to avoid program crashes  in case of using TwoWay Binding for read-only property.

There are templates that are defined by default:

* Boolean (BooleanReadOnly)
* String (StringReadOnly)
* Single (SingleReadOnly)
* Double (DoubleReadOnly)
* Int32 (Int32ReadOnly)
Enum type has special templates that can be redefined:

* EnumValue (EnumValueReadOnly)
* FlagsValue (FlagsValueReadOnly)

For example, if you want to override enum’s template it’s enough to define template and set “EnumValue” as a key:

```xml
<UserControl ...>
    <UserControl.Resources>
        <DataTemplate x:Key="EnumValue">
            <ListBox ItemsSource="{Binding Items}" SelectedItem="{Binding Value}"/>
        </DataTemplate>
    </UserControl.Resources>

    <ObjectEditor:ObjectEditor Value="{Binding}" Templates="EnumValue" IsReadOnly="False"/>
</UserControl>
```

Picture 8 shows the form’s view with enum’s template.

![Picture 8](http://download-codeplex.sec.s-msft.com/Download?ProjectName=objecteditor&DownloadId=894210)

Picture 8.

If there is no defined template for edited object, default template will be used.
For example, you have the class:

```c#
public enum MyEnum
{
	Enum1,
	Enum2
}

public class ListClass
{
	[ShowInView]
	public string Text { get; set; }

	[ShowInView
	public MyFlags EditFlag { get; set; }

	public ListClass()
	{
	}
}

public class TestPresenter : NotificationObject
{
	[ShowInView]
	public ListClass Class { get; set; }

	[ShowInView]
	public List<ListClass> ClassList { get; set; }

	public TestPresenter()
	{
		Class = new ListClass { Text = "Class", EditFlag = MyFlags.Flag1 };

		ClassList = new List<ListClass>
		{
			new ListClass { Text = "Class 1", EditFlag = MyFlags.Flag1 },
			new ListClass { Text = "Class 2", EditFlag = MyFlags.Flag2 }
		};
	}
}
```

XAML has the code:

```xml
<UserControl ...>
    <ObjectEditor:ObjectEditor Value="{Binding}" IsReadOnly="False"/>
</UserControl>
```

Picture 9 shows the form’s view for this class.

![Picture 9](http://download-codeplex.sec.s-msft.com/Download?ProjectName=objecteditor&DownloadId=894211)

Picture 9.

By default, such objects are displayed as collapsed items to avoid recursive building of tree properties because it takes long time.

Picture 10 shows the form’s view with expanded items.

![Picture 10](http://download-codeplex.sec.s-msft.com/Download?ProjectName=objecteditor&DownloadId=894212)

Picture 10

To change it, you need to define a template for such objects.

In some cases, you need to change default displaying composition, but it’s not enough to define user templates. For example, you want to change the following class composition:

```c#
public class TestPresenter : NotificationObject
{
	[ShowInView]
	public List<string> StringList { get; set; }

	public TestPresenter()
	{
		StringList = new List<string> { "text 1", "text 2" };
	}
}
```

XAML has the code:

```xml
<UserControl ...>
    <ObjectEditor:ObjectEditor Value="{Binding}" IsReadOnly="True"/>
</UserControl>
```

Picture 11 shows the form’s view with default data template.

![Picture 11](http://download-codeplex.sec.s-msft.com/Download?ProjectName=objecteditor&DownloadId=894213)

Picture 11

Class CollectionValue is responsible for the list displaying and you need to define new template in this case:

```xml
<UserControl ...> 
    <UserControl.Resources>
        <Style x:Key="LabelStyle">
            <Setter Property="TextBlock.VerticalAlignment" Value="Center"/>
            <Setter Property="TextBlock.FontWeight" Value="Bold"/>
            <Setter Property="TextBlock.Margin" Value="5,5,5,5"/>
        </Style>
        <DataTemplate DataType="{x:Type ObjectEditor:CollectionValue}">
            <StackPanel>
                <TextBlock Text="{Binding}" Style="{StaticResource LabelStyle}"/>

                <ListBox ItemsSource="{Binding Items}"/>
            </StackPanel>
        </DataTemplate>
    </UserControl.Resources>

    <ObjectEditor:ObjectEditor Value="{Binding}" IsReadOnly="True"/>
</UserControl>
```

Picture 12 shows the form’s view with redefined template.

![Picture 12](http://download-codeplex.sec.s-msft.com/Download?ProjectName=objecteditor&DownloadId=894214)

Picture 12

There are visual classes that you can also redefine:
* AbstractValue – base class to edit any property of object. 
* CollectionValue – class to edit a list property.
* ObjectEditor – the main class to edit object.?