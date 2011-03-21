Note: the following text shows how to change the default rendering behavior for a single instance of table_for. To globally change the rendering behavior for all of your table_for uses, see [[Defining-your-own-reusage-table_for-implementation]].

Let's say you really don't like the way that table_for is generating its HTML. Because table_for is built using blocks, every aspect of the table may be customized. You may find it useful to familiarize yourself with the different blocks components that make up table_for by examining the view template for table_for (https://github.com/hunterae/blocks/blob/master/app/views/blocks/_table.html.erb). 

For example, say you don't like the fact that the rendered table uses "thead" and "tbody" and would like to simply avoid using those surrounding tags. A Quick look at the _table.html.erb file and we see the lines:

    <%= table.use :table do |options| %>
      <%= content_tag :table, options[:table_html] do %>
        <%= table.use :thead %>
        <%= table.use :tbody %>
      <% end %>
    <% end %>

This is the code that starts the rendering process for the table. It calls "table.use :table" and provides a default implementation of :table (the parameter to the blocks.use :table call). The default implementation for :table creates the table element using the content_tag helper method, and then utilizes two blocks, :thead and :tbody, which are defined elsewhere in the _table.html.erb file. Tracking down the two blocks definitions :thead and :tbody, we see the following source code:

```
<%= table.define :thead do %>
  <thead>
    <%= table.use :header_row %>
  </thead>
<% end %>

<%= table.define :tbody do %>
  <tbody>
    <%= table.use :rows %>
  </tbody>
<% end %>
```

Here we see that the definitions for :thead and :tbody are nothing more than wrappers for the blocks :header_row and :rows, with the "thead" and "tbody" elements around them. Then it becomes a simple matter of changing the definition of the :table block to use the :header_row and :rows blocks instead of the :thead and :tbody blocks. Our new usage for table_for would then look something like this:

```
<%= table_for @assignments do |table| %>
  <%= table.define :table do |options| %>
    <%= content_tag :table, options[:table_html] do %>
      <%= table.use :header_row %>
      <%= table.use :rows %>
    <% end %>
  <% end %>

  <%= table.column :edit %>
  ...
<% end %>
```

Here, we are overriding the default definition of :table that was defined within _table.html.erb and providing a new one that bypasses the usage of :thead and :tbody.

***

Alternatively, we could have solved this problem by overriding our definitions of the :thead and :tbody blocks as follows:

```
<%= table_for @assignments do |table| %>
  <%= table.define :thead do %>
    <thead>
      <%= table.use :header_row %>
    </thead>
  <% end %>

  <%= table.define :tbody do %>
    <tbody>
      <%= table.use :rows %>
    </tbody>
  <% end %>

  <%= table.column :edit %>
  ...
<% end %>
```