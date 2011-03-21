The most straightforward way to start using Blocks is with the "use" method. Anywhere in your view, you can simply type:

```
<%= blocks.use :some_block_name %>
```

When the page is rendered, Blocks will attempt to translate that method call into code defined elsewhere. To learn exactly how it does this, see [[Render Order]]. 

If the preceding is all that we did, we wouldn't see anything rendered. However, if a block by that name has already been defined elsewhere, using the "define" method, the code within the "define" block will be render in place of the call to "use" that block.

For example, say we had the following block definition written somewhere before the use of the block:

```
<%= blocks.define :some_block_name do |options| %>
  This is the definition for some block.<br />
<% end %>
...
Welcome to our page.<br />
<%= blocks.use :some_block_name %>
Blocks is awesome!
```

We would see the following output:

```
Welcome to our page.
This is the definition for some block.
Blocks is awesome!
```

## Passing in Parameters to Blocks
Passing parameters into defined blocks is simple - they are simply passed in as a hash:

```
<%= blocks.define :some_block_name do |options| %>
  Hello <%= options[:name] %><br />
<% end %>
...
Welcome to our page.<br />
<%= blocks.use :some_block_name, :name => "User" %>
Blocks is awesome!
```

We would see the following output:

```
Welcome to our page.
Hello User.
Blocks is awesome!
```

## Overriding Default Arguments

Blocks can be provided default arguments in their definition, and any defaults can be overwritten when those blocks are used:

```
<%= blocks.define :some_block_name, :first_name => "Timmy", :last_name => "O'Toole" do |options| %>
  Hello <%= options[:first_name] %> <%= options[:last_name] %><br />
<% end %>
...
Welcome to our page.<br />
<%= blocks.use :some_block_name, :last_name => "Taylor" %>
Blocks is awesome!
```

We would see the following output:

```
Welcome to our page.
Hello Tim Taylor.
Blocks is awesome!
```

## Replacing a Block Definition

If "blocks.define" is called on a block that already exists, the original definition will still be used. In order to replace an existing definition, we need to call "blocks.replace":

```
<%= blocks.define :some_block_name, :first_name => "Timmy", :last_name => "O'Toole" do |options| %>
  Hello <%= options[:first_name] %> <%= options[:last_name] %><br />
<% end %>

<%# This block definition will not be used %>
<%= blocks.define :some_block_name do |options| %>
  New Block Definition that will not be used<br />
<% end %>

<%# Proper way to replace a block %>
<%= blocks.replace :some_block_name do |options| %>
  Replaced block definition<br />
<% end %>
...
Welcome to our page.<br />
<%= blocks.use :some_block_name, :last_name => "Taylor" %>
Blocks is awesome!
```

We would see the following output:

```
Welcome to our page.
Replaced block definition
Blocks is awesome!
```

## Providing a Default Implementation for a block

It is possible to define what a block should render when "blocks.use" is called and no existing block definition can be found for the specified block name. See [[Providing a Default Implementation of a Block]] for details.

## Specifying Your Blocks Inline

Every example on this page has involved defining blocks inline (i.e. using the "blocks.define" method call).

## Specifying Your Blocks as Controller-level Partials

It is possible to define all of the code that is supposed to be rendered when "blocks.use" is called on a controller-by-controller basis. Instead of the syntax of using "blocks.define", all of the code to be rendered would be encapsulated in a partial within the controller's view directory. See [[Specifying Your Blocks as Controller-level Partials]] for details.

## Specifying Your Blocks as Global Partials

It is also possible to define all of the code globally that is supposed to be rendered when "blocks.use" is called. As with controller-level Partials, all of the code to be rendered would be encapsulated in a partial within the global blocks view directory (views/blocks by default). See [[Specifying Your Blocks as Global Partials]] for details.