table_for is a useful way of building tables while minimizing the amount of code that needs to be written. table_for is best demonstrated with an example that covers all of its features:

    <%= table_for @assignments, 
                 :scope => :admin, 
                 :table_html => {:id => "assignment-table"},
                 :header_html => {:style => "color:red"},
                 :row_html => {:class => lambda { |parameters| cycle('odd', 'even')}},
                 :column_html => {:style => "color:green"} do |table| %>

      <%= table.header :status do %>
        <%= search_order_link_to(search_admin_assignments_path, :status) %>
      <% end %>

      <%= table.column :edit %>
      <%= table.column :status %>
      <%= table.column :editor do |assignment| %>
        <%= assignment.user.username %>
      <% end %>
      <%= table.column :label => "# Tasks" do |assignment| %>
        <%= assignment.tasks.length %>
      <% end %>
    <% end %>

In this example, we have specified that we want 8 different columns rendered for our table. 

The first column, "edit" is a block that is provided by table_for that will created a column labeled "Edit" with an edit link that is generating using each record in the @assignments array that is looped over. Since a scope of :admin is passed into this block (and all blocks, since it is a global parameter passed into table_for), the edit link will been within the admin scope, i.e. /admin/assignments/:id/edit.

The second column, "status" will use its block name "status" titleized as the column header, and will simply send :status to each record in the @assignments array that is looped over. 