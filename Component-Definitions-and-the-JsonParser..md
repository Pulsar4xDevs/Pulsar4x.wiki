The Json parser uses NCalc https://github.com/ncalc/ncalc/ and comes with builtin functions: https://github.com/ncalc/ncalc/wiki/Functions

In addition we've added a number of custom functions:
| Function Name | Arguments |
| ------------- | --------- |
| Ability | (string) Name of another attribute on the component |
| EnumDict | (string) Type name of the enum |
| TechData | (GuidString) Guid of the Tech |
| TechLevel | (GuidString) Guid of the Tech |
| CargoType | (GuidString) Guid of the CargoType |
| GuidString | (string) Guid in string format |
| AtbConstrArgs | List of arguments used in associated datablob constructor |
| ExhaustVelocityLookup | (GuidString) Guid of an ICargoable that has an ExhaustVelocityFormula |

## TechSD 
TechSD is fairly straightforward and simple.
The class for this is located here: https://github.com/Pulsar4xDevs/Pulsar4x/blob/ECS-CrossPlatform/Pulsar4X/Pulsar4X.ECSLib/StaticData/TechSD.cs

### Tech Formula Fields:
- DataFormula  
- CostFormula      

### Tech Parameters:
Currently there is only one:
- [Level]    
Returns the Level that a faction currently has researched to for this Tech:
    factionTechs.LevelforTech(tech));   

### Tech Formula
Currently there are only the built in formula found here:
https://github.com/ncalc/ncalc/wiki/Functions

### Tech Json Example ###
    "Name": "Maximum Engine Power Modifier",
    "Description": "",
    "ID": "b8ef73c7-2ef0-445e-8461-1e0508958a0e",
    "MaxLevel": 7,
    "DataFormula": "[Level] * 1.5",
    "Category": "PowerAndPropulsion",
    "Requirements": {
        "List": []
        },
    "CostFormula": "[Level] * 1"

### Tech C# Example
    TechSD enginePowerModMax = new TechSD();
    enginePowerModMax.ID = new Guid("b8ef73c7-2ef0-445e-8461-1e0508958a0e");
    enginePowerModMax.MaxLevel = 7;
    enginePowerModMax.DataFormula = "[Level] * 1.5";
    enginePowerModMax.Name = "Maximum Engine Power Modifier";
    enginePowerModMax.Description = "";
    enginePowerModMax.Category = ResearchCategories.PowerAndPropulsion;
    enginePowerModMax.CostFormula = "[Level] * 1";
    enginePowerModMax.Requirements = new JDictionary<Guid, int>();

### ComponentSD
These define both Ship components, and Installations.
The core of the game engine sees ShipComponents and Installations as the same type of object.
The engine code reads the json files, json files which are labled "ComponentTemplates" ie:
`"Type": "ComponentTemplates",` at the top of the file are treated as a json dictionary of components.
the key is a guid which represents the component template's ID, and the value is data which makes up the component. (at some point I might change this and make it save to a list instead of a kvp dictionary)
Most of the entries at the start of each json ComponentTemplate should make sense:

`"Name":` a text field for the name of the component
`"Description":` a text field for the description of the component
`"ID":` a guid entry, this should match the key
`"MassFormula":` a formula entry which calculates the mass of the component
`"VolumeFormula":` a formula entry which calculates the volume of the component
`"HTKFormula":` a formula entry which calculates the hitpoints of the component
`"CrewReqFormula":` a formula entry which calculates the crew requirement of the component
`"ResourceCostFormula":` this should be a key,value pair dictionary. the key should be the ID of a mineral or refined material. The value is the amount, and can be a formula. 
"ResearchCostFormula":` a formula entry which calculates the research cost requirement of the component (components typicaly need to be researched after they've been designed by the player, can be 0)
"CreditCostFormula":` a formula entry which calculates the credit cost requirement of the component (not currently used anywhere)
"BuildPointCostFormula":` a formula entry which calculates the construction cost requirement of the component
"MountType":` this should be a comma separated list, see bellow for a list of ComponentMountTypes, describes what this can be installed on. 
"CargoTypeID":` if the above list includes "ShipCargo" this should have a guid which matches one of the CargoType guid in CargoTypes.json
"IndustryTypeID":` this should match one of the IndustryType guid from the IndustryTypes.json an industry component which can construct this type of industry item will be able to make this.
`"ComponentAbilitySDs":` this is a list of "ComponentAbilitySD" each of these "attributes" (should be attributes, note to self to fix this) help define what the component design ui displays in game. if one of these attributesis tagged as `DataBlobArgs()` and has the `AbilityDataBlobType` it will attempt to create a hardcode attribute of the datablobtype (needs renaming) when the component template is loaded. these define what the component is actualy capable of doing once installed on a ship or colony. 

### ComponentSD Parameters: ###

As of this writing there are:
- ~~[Size]~~ (renamed to [Mass])
- [Mass]
- [Volume]    
- [Crew]
- [HTK]
- [ResearchCost]
- [MineralCosts]
- [CreditCost]
- [GuidDict] This is a special one used to get a dictionary for the DataBlobArgs() function

### ComponentSD Formula ###
As well as the built in ones found here:
https://github.com/ncalc/ncalc/wiki/Functions
We also have:
- Ability(int index) this returns the ability at the given index
- Ability('Ability Name') this returns the ability of the given name. 
- TechData(Guid techGuid)
- DataBlobArgs() this will return a list<object> filled with each of the parameters fed it. used in an AbilitySD that has the DataBlobType set.
- GuidString(Guid someGuid) this will return a guid, used in conjunction with DataBlobArgs when a guid needs to be passed as an argument for datablob creation.
- EnumDict(EnumType) this is used in conjunction with the dictionary.

### ComponentMountTypes: ###
- ShipComponent       
- ShipCargo           
- PlanetInstallation  
- PDC                 
- Fighter             

### Component Json Example: Engine ###
    "Name": "Engine",
    "Description": "Moves a ship",
    "ID": "e76bd999-ecd7-4511-ad41-6d0c59ca97e6",
    "SizeFormula": "Ability(0)",
    "SizeGuiHint": "GuiSelectionMaxMin",
    "HTKFormula": "Max(1, [Size] / 100)",
    "HTKGuiHint": "GuiTextDisplay",
    "CrewReqFormula": "[Size]",
    "CrewReqGuiHint": "GuiTextDisplay",
    "MineralCostFormula": {
    "List": [
      {
        "Key": "2d4b2866-aa4a-4b9a-b8aa-755fe509c0b3",
        "Value": "[Size] * 8"
      }
    ]
    },
    "MineralCostGuiHint": "GuiTextDisplay",
    "ResearchCostFormula": "[Size] * 10",
    "ResearchCostGuiHint": "None",
    "CreditCostFormula": "[Size]",
    "CreditCostGuiHint": "GuiTextDisplay",
    "MountType": {
    "List": [
      {
        "Key": "ShipComponent",
        "Value": true
      },
      {
        "Key": "ShipCargo",
        "Value": true
      },
      {
        "Key": "PlanetFacility",
        "Value": false
      },
      {
        "Key": "PDS",
        "Value": false
      }
    ]
    },
    "ComponentAbilitySDs": [
    {
      "Name": "Engine Size",
      "Description": "",
      "GuiHint": "GuiSelectionMaxMin",
      "MaxFormula": "2500",
      "MinFormula": "1",
      "AbilityFormula": "250"
    },
    {
      "Name": "Engine Type",
      "Description": "Type of engine Tech",
      "GuiHint": "GuiTechSelectionList",
      "GuidDictionary": {
        "List": [
          {
            "Key": "35608fe6-0d65-4a5f-b452-78a3e5e6ce2c",
            "Value": ""
          },
          {
            "Key": "c827d369-3f16-43ef-b112-7d5bcafb74c7",
            "Value": ""
          },
          {
            "Key": "db6818f3-99e9-46c1-b903-f3af978c38b2",
            "Value": ""
          },
          {
            "Key": "f3f10e56-9345-40cc-af42-342e7240355d",
            "Value": ""
          }
        ]
      },
      "AbilityFormula": "TechData('f3f10e56-9345-40cc-af42-342e7240355d')"
    },
    {
      "Name": "Engine Consumption vs Power",
      "Description": "More Powerfull engines are less efficent for a given size",
      "GuiHint": "GuiSelectionMaxMin",
      "MaxFormula": "TechData('b8ef73c7-2ef0-445e-8461-1e0508958a0e')",
      "MinFormula": "TechData('08fa4c4b-0ddb-4b3a-9190-724d715694de')",
      "AbilityFormula": "1"
    },
    {
      "Name": "Engine Power",
      "Description": "Move Power for ship",
      "GuiHint": "None",
      "AbilityFormula": "Ability(1) * [Size]"
    },
    {
      "Name": "Engine Power",
      "Description": "Move Power for ship",
      "GuiHint": "None",
      "AbilityFormula": "DataBlobArgs(Ability(3))",
      "AbilityDataBlobType": "Pulsar4X.ECSLib.EnginePowerDB"
    },
    {
      "Name": "Fuel Consumption",
      "Description": "From Tech",
      "GuiHint": "None",
      "AbilityFormula": "TechData('8557acb9-c764-44e7-8ee4-db2c2cebf0bc') * Pow(Ability(3), 2.25)"
    },
    {
      "Name": "Fuel Consumption",
      "Description": "Size Mod",
      "GuiHint": "GuiTextDisplay",
      "AbilityFormula": "DataBlobArgs(Ability(3) - Ability(3) * [Size] * 0.002)",
      "AbilityDataBlobType": "Pulsar4X.ECSLib.FuelUseDB"
    },
    {
      "Name": "Thermal Signature Reduction",
      "Description": "",
      "GuiHint": "GuiSelectionMaxMin",
      "MaxFormula": "0",
      "MinFormula": "0.5",
      "AbilityFormula": "0"
    },
    {
      "Name": "Thermal Signature",
      "Description": "",
      "GuiHint": "GuiTextDisplay",
      "AbilityFormula": "DataBlobArgs(Ability(3) * Ability(7),0)",
      "AbilityDataBlobType": "Pulsar4X.ECSLib.SensorSignatureDB"
    }
    ]


## ComponentTemplateSD is made up of a list of ComponentTemplateAbilitySD:
This describes a ship components attributes and sets formulas and guihints to define whether an ability is player adjustable and/or/if it derives it's values from other abilities or tech.
## StaticToDesign factory:
This Takes a ComponentTemplateSD, factionTechDB, and the StaticDataStore, and builds  a ComponentDesignDB and ComponentAbilityDesignDBs
doing so it creates a ChanedExpression parser for each formula in the ComponentTemplateSD and ComponentTemplateAbilitySD The Gui will take this, allow teh user to input values where defined, re-calculating the formula and returning the ComponentDesignDB back to the lib, passing it to:
## DesignToDesignEntity factory:
Takes the ComponentDesignDB, builds ability Datablobs and adds them to an Entity, creating a Component Entity of that type of component. it also creates a TechSD* and adds it to the factions ResserchableTechs dictionary.

*Arguably SDs should not be created in the middle of the game, however this SD does not go into the static datastore, only into the faction's TechDB. we could create another DB for this, however it'd be an almost exact mirror of the SD, so it seems a little pointless...
