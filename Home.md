`const float DefaultFontSize = 1.0f;
const string PanelPrefix = "ShowResources_";
List<string> ProcessingItemTypes = new List<string>{
	"Ore",
	"Ingot",
	"Component"
};
const string NumberFormat = "#,0.0##";

public Program()
{
	Runtime.UpdateFrequency = UpdateFrequency.Update10;
}

void Main(string arguments)
{
	if(ProcessingItemTypes?.Count == 0){return;}
	Dictionary<string, ItemTypeProcess> ProcessItems = new Dictionary<string, ItemTypeProcess> {};
	foreach (string Type in ProcessingItemTypes)
	{
		ProcessItems.Add(Type, new ItemTypeProcess());
	}
	List<IMyTerminalBlock> Blocks = new List<IMyTerminalBlock>();
	GridTerminalSystem.GetBlocks(Blocks);
	
	foreach (IMyTerminalBlock block in Blocks)
	{
		ProcessPanel(ProcessItems, block);
		ProcessBlockInventory(ProcessItems, block);
	}
	FillResults(ProcessItems);
}

void ProcessPanel(Dictionary<string, ItemTypeProcess> ProcessItems, IMyTerminalBlock block)
{
	if(block is IMyTextPanel)
	{
		IMyTextPanel panel = (IMyTextPanel)block;
		if (panel.IsFunctional && panel.IsWorking && panel.CustomName.Trim().StartsWith(PanelPrefix))
		{
			foreach (var CurItm in ProcessItems)
			{
				if(panel.CustomName.Trim().StartsWith(PanelPrefix + CurItm.Key))
				{
					if(!ProcessItems[CurItm.Key].Panels.ContainsKey(CurItm.Key))
					{
						ProcessItems[CurItm.Key].Panels.Add(panel.CustomName.Trim(), panel);
					}
					break;
				}
			}
		}
	}
}

void ProcessBlockInventory(Dictionary<string, ItemTypeProcess> ProcessItems, IMyTerminalBlock block)
{
	if (block.HasInventory)
	{
		for (int j = 0; j < block.InventoryCount; j++)
		{
			List<MyInventoryItem> BlockItems = new List<MyInventoryItem>();
			block.GetInventory(j).GetItems(BlockItems, null);
			foreach (MyInventoryItem item in BlockItems)
			{
				if (item.Amount > 0 && ProcessItems.ContainsKey(item.Type.TypeId.ToString()))
				{
					if(ProcessItems[item.Type.TypeId.ToString()].TypeAmounts.ContainsKey(item.Type.SubtypeId.ToString()))
					{
						ProcessItems[item.Type.TypeId.ToString()].TypeAmounts[item.Type.SubtypeId.ToString()] += (float)item.Amount;
					}
					else
					{
						ProcessItems[item.Type.TypeId.ToString()].TypeAmounts.Add(item.Type.SubtypeId.ToString(), (float)item.Amount);
					}
				}
			}
		}
	}
}

void FillResults(Dictionary<string, ItemTypeProcess> ProcessItems)
{
	foreach (var Item in ProcessItems)
	{
		if(Item.Value.Panels.Count > 0 && Item.Value.TypeAmounts.Count > 0)
		{
			int CurPanel = 0;
			int PanelLines = (int)Math.Ceiling(17 / Item.Value.Panels.ElementAt(CurPanel).Value.FontSize);
			int CurLine = 0;
			string PanelText = $"{Item.Key} ({CurPanel + 1})\n";
			foreach(var CurType in Item.Value.TypeAmounts)
			{
				CurLine++;
				if(CurLine < PanelLines)
				{
					PanelText += $"{CurType.Key}: {CurType.Value.ToString(NumberFormat)}\n";
				}
				else
				{
					if(CurPanel + 1 < Item.Value.Panels.Count)
					{
						Item.Value.Panels.ElementAt(CurPanel).Value.WriteText(PanelText.Remove(PanelText.Length - 1));
						CurPanel++;
						CurLine = 0;
						PanelLines = (int)Math.Ceiling(17 / Item.Value.Panels.ElementAt(CurPanel).Value.FontSize);
						PanelText = $"{Item.Key} ({CurPanel + 1})\n{CurType.Key}: {CurType.Value.ToString(NumberFormat)}\n";;
					}
					else
					{
						Item.Value.Panels.ElementAt(CurPanel).Value.WriteText($"{Item.Key} ({CurPanel + 1})\nNo other panels to show all rows");
						break;
					}
				}
			}
		}
	}
}

class ItemTypeProcess
{
	public SortedList<string, IMyTextPanel> Panels;
	public Dictionary<string, float> TypeAmounts;
	public ItemTypeProcess()
	{
		Panels = new SortedList<string, IMyTextPanel>();
		TypeAmounts = new Dictionary<string, float>();
	}
}`