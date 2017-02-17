## [NuGet](https://www.nuget.org/packages/OSE/)

## One sentence

This lib allows you to create a mechanism of upgrading persistent storage up to current version and make it consistent with your current class layout.

## Details

The idea comes from SQL world. When you dealing with SQL databases, this is pretty straightforward and there are a lot of tools to automate it. Ideally a build process can craft an upgrade script by itself or might be assisted for complex upgrade scenarios. After each script, special table that contain version number is maintained. This allows you to upgrade client database of any version to the current class layout and eliminates need of keeping legacy fields in a class. A key to success of this scripting strategy is the fact that SQL scripts don't need a class, don't need you model library at all. It is all free and dynamic.

But 90% of applications don't need SQL, they just need simple object storage and probably have to read it one time while keeping all in RAM. So, I decided, why don't I create the similar upgrade thing for simple storage, like XML, XAML, Json, Protobuf? The upgrade steps (lifters) have no idea about underlying types, there is no types at all... you can't relay on any current type layout at all, because 2 years ago the type not just had completely different set of members, but also, it might be already completely removed and restructured. The lack of such tool leads to requirements of keeping legacy structure for a long time, but now - you are the architect of your model.

## Quick example

Old XAML Storage:
```xaml
	<Case1 xmlns='test' Version='1'>
		<Case1.Items>
			<Case1Item Name='Bob' />
			<Case1Item Name='Alice' />
		</Case1.Items>
	</Case1>
```
Current model:
```csharp
	public class Case1
	{
		public decimal Version { get; set; }

		public List<Case1Item> Items2 { get; } = new List<Case1Item>();
	}

	public class Case1Item
	{
		public string FirstName { get; set; }
		public DateTime CreatedDate { get; set; }
	}
```
Please, note that ```Case1Item.FirstName``` is actually just ```Name``` in old XAML and ```Items2``` been ```Items```

Upgrade evolver:
```csharp
	public class Case1Evolver : ReflectionEvolver
	{
		public void Upgrade_1_to_5_rename_field(dynamic state)
		{
			foreach (var item in state.Items)
			{
				item.FirstName = item.Name;
				item.Name = null;
			}
		}

		public void Upgrade_5_to_10_add_required_field(dynamic state)
		{
			foreach (var item in state.Items)
			{
				item.CreatedDate = DateTime.UtcNow.Date;
			}
		}

		public void Upgrade_10_to_15_rename_col(dynamic state)
		{
			state.Items2 = state.Items;
			state.Items = null;
		}
	}
```
How to use it:
```csharp
	xaml = new Case1Evolver().UpgradeDatabaseXaml(xaml);
	var myModel = (Case1)XamlServices.Parse(xaml); // Just FYI: this is .Net services
```