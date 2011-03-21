Blocks provides a very convenient way to specify blocks that are to be rendered before a specific block or after a specific block. For example:

```
  <%= blocks.define :some_block do %>
    Some Block
  <% end %>
  
  <%= blocks.before :some_block do %>
    Before 1
  <% end %>
  
  <%= blocks.prepend :some_block do %>
    Before 2
  <% end %>
  
  <%= blocks.after :some_block do %>
    After 1
  <% end %>
  
  <%= blocks.append :some_block do %>
    After 2
  <% end %>
```
  
Here, "blocks.before" is synonymous with "blocks.prepend" and "blocks.after" is synonymous with "blocks.append". Now, if somewhere, we called:

```
  <%= blocks.use :some_block %>
``` 
 
We would see: "Before 1 Before 2 Some Block After 1 After 2". 

What's particularly useful about this is that it doesn't matter if the "before" / "prepend" and "after" / "append" some before or after the "block.define" call. The only thing that matters is that the "blocks.define" occurs before the "blocks.use" call.