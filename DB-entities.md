## The servant DB entities
### block_type
In this table are stored all the possible block that a user can add in a workflow. Per each record in the data JSON field are specified all the characteristics and parameters that it accept and need.

refs: [How to add a new block](https://github.com/TrentoCrowdAI/servant-api/wiki/How-to-add-new-Blocks)

### cache
This table is used to store all the results of the executions of the blocks, so when a block has finished its execution the result is stored here. In case of a block with the property toCache set to true automatically the system try to retrieve a result from a previous execution of that block in the same workflow but in a previous run. Each cache item is related to a workflow's run.

### item
Each record of this table is a task of a crowdsourcing site. It could be a task which needs to be judged by a worker or a gold item. Each item is related to a project.

The gold items are set in the figure-eight standard, so with _GOLD at the end of the property name.

### project
In this table are stored projects. A project is set of workflows and items, it allows to easily group this resources.

### project_collaborations

### run


### template_do

### user

### workers_of_workflow

### workflow