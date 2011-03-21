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