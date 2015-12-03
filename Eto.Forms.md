#Stuff about Eto.Forms go here.


#How to setup Visual Studio:
To start creating Eto forms you'll want to get the Eto.Forms Visual Studio Addin.
This will give you the templates for creating a new view.
It's pretty easy, just follow the simple instructions here:
https://github.com/picoe/Eto/wiki/Quick-Start 

Once that's downloaded, installed and VS has restarted, you should be able to Add, New Item, Eto.Forms...
you've got three options from there:
Eto.Forms Panel
Eto.Forms Panel(Json)
Eto.Forms Panel(Xaml)

I'm writing this wiki as I do this myself, so I'm guessing here, but I think the plain Panel is like you're oldschool winforms where you do it all in the 'codebehind'
Panel(Json) and Panel(Xaml) are your more wpf/mvvm style, described in json or xaml respectively.
I'm going to have a go at converting my previously created wpf ScientistUC to eto so I'm going to try Panel(xaml) and hope I don't have to do *too* much to convert it.

Next you'll get a set of options for the base class, I'm choosing Panel here since it's a usercontrol that's meant to be a subcomponent of a form.

after VS has requested installing the xaml serialiser or whatever it was and blah blah, you should get a split screen view, the top is a visual feedback of the xaml code you write in teh bottom half. 

first gotcha is that `<Grid>` in Eto is an abstract class, you'll want one of it's children. I went with `<TableLayout>`  
second gotcha is that you add objects to the cells instead of the WPF way of setting the row and column on the object ie:  
WPF:     

    <Grid>
      <Grid.RowDefinitions>
        <RowDefinition Height="24"/>
        <RowDefinition Height="24"/>
      </Grid.RowDefinitions>
    </Grid>
    <Label  Grid.Row="0" Grid.Column="0" Text="FirstLabel" />
    <Label  Grid.Row="0" Grid.Column="1" Text="SecondLabel" />

ETO:     

    <TableLayout>
      <TableRow>
        <Label Text="FirstLabel" />
        <Label Text="SecondLabel" />
      </TableRow>
    </TableLayout>

##DataBinding: 
The version we're using currently doesn't have full databinding in the xaml, there is a limited amount however in eto's dev branch, and will be expanded on, till we've got that version of the eto lib in pulsar though, we'll have to do much of it in the "behind code"

###Databinding modes:
Eto supports dual way databinding as well as one way (either direction). There are two forms of databinding: direct and indirect (delegated). 

Delegated dualbinding is what you will use to bind the form elements to the VM, via the dataContext variable (every form control has this). Most form elements have simple shortcuts to bind properties indirectly. Indirect is also what you **must** use if you write the bindings in xeto.

Direct is useful if you want to bind two completely arbitrary properties together (same type of course), or if you need to bind on some property or subproperty that is not directly accessible on the VM. For example, if you set the VM as the dataContext (this is the normal way to do things), you cannot indirectly bind to inner data of that VM. Eg, If a VM has the property StarSystem, you *can* bind that to a form element (say a select box of star systems) and it is handled fine, but you *cannot* indirectly bind to StarSystem's properties, say StarSystems.Stars. That requires a direct binding.

check out Views/SystemView for one example

check here for more info: https://github.com/picoe/Eto/wiki/Data-Binding

##Other Differences:
###Control referencing:
In WPF Xaml we set the control name thus:  
`<Label Name="MyFooName"/>`  
In xeto we do it with ID:    
`<Label ID="MyFooName"/>`

