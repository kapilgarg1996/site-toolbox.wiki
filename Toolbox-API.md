Assuming you have already setup toolbox and the name you are using is `Toolbox`.

### Methods:

#### addTool(tool_id, tool, tool_config)

This method adds a tool to the toolbox. `tool_id` is any string which describes a tool. `tool` is a specific string which tells the toolbox which tool to add. `tool_config` is the configuration of the tool. 

With each unique tool_id, you can have many tools of the same type inside your toolbox. For example, currently there is only one tool present which is `backtotop`. You can add this tool to your toolbox by `Toolbox.addTool('tool1', 'backtotop', {})`. You can add another backtotop tool by assigning different id to it.
`Toolbox.addTool('tool2', 'backtotop', {})`. This way, there will be two backtotop buttons in your web app. Although this is not relevant for this tool but there will be tools rolling out in near future of which you'll want to have multiple copies.

If you assign the same id to a different tool type then this will generate an error. And if you assign same id to same tool type with different configuration then it will override previous tool configuration.

#### removeTool(tool_id)

This method removes a tool from your toolbox. Removal of tool leads to it destruction.

#### modifyTool(tool_id, tool_config)

This method changes the configuration of the given tool.