When Blocks sees the code:

```
<%= blocks.use :some_block_name, :parameter1 => "value1", :parameter2 => "value2" %>
```

It's going to attempt several ways of finding a block by the name :some_block_name.

1. First, it's checks if a block has already been defined inline using syntax like "<%= blocks.define :some_block_name do |options| ... end.
2. If such a block does not exist, Blocks looks for a partial within the currently executing controller's view directory. For example, if the controller rendering the view is the stories controller, Blocks will check for a partial called "views/stories/_some_block_name.html.erb" (or "views/stories/_some_block_name.haml.erb") 
3. If the partial in step 2 does not exist, Blocks will look for a partial within the global blocks view directory (views/blocks by default) called "views/blocks/_some_block_name.html.erb.
4. If the partial in step 3 does not exist, nothing will be rendered for this block.

This changes slightly if a default definition is provided for the block being used, i.e.

```
<%= blocks.use :some_block_name, :parameter1 => "value1", :parameter2 => "value2" do |options| %>
  <%= options[:parameter1] %>
  <%= options[:parameter2] %>
<% end %>
```

Now, the render order for Blocks will be:

1. First, it's checks if a block has already been defined inline using syntax like "<%= blocks.define :some_block_name do |options| ... end.
2. If such a block does not exist, Blocks will use the default definition provided by the call to "blocks.use :some_block_name".