Welcome to the simple-php-templates wiki!

# Goals

* Provide dirt-simple PHP templates that are both powerful and lightweight
* Support basic constructs such as if/else blocks, loops, language variables, events, and template includes
* Stay within a 10KB footprint
* Gracefully handle unset variables and basic errors
* Perform auto-escaping for built-in XSS protection
* Perform at native PHP-speeds

This engine is ideal for small, simple, or quick projects. It is designed to be flexible, powerful, and easy-to-use. Despite its very small footprint, it has been created specifically to have all of the features necessary to quickly get a project off the ground. 

# Installation

* Include the template_engine.php file in your project: 
* Create a new instance of template_engine()
* Create a templates/ directory
* Create a templates/cache directory 
* [Optional] Create a languages/english directory (or whichever locale you choose)

```php
require("template_engine.php");

// Creates a new template engine, look for languages in languages/english
$templates = new template_engine("english"); 

// Render templates/page.html
$templates->render("page"); 
```
**With Languages**

* Create a new language file under languages/english/lang_file.lang.php
* Inside of this lang file, create an array with language strings: `$l['string1'] = "value"; $l['string2'] = "another value";`
* Initialize the template engine: 

```php
require("template_engine.php");

// Creates a new template engine, look for languages in languages/english
$templates = new template_engine("english"); 
$templates->load_lang("lang_file");

// Render templates/page.html
$templates->render("page"); 
```
# FAQ & Documentation

**Why not use Twig or Blade?**

For larger projects (or those using Composer to manage dependencies), larger template engines may be ideal. These engines support features that are are very comprehensive for complex projects. However, these engines are also much larger. They require much more work to fully implement and have a significantly larger footprint to include. Additionally, syntax is more complex and more difficult to learn. 

This engine is intended for projects that would otherwise avoid using template engines due to footprint or size requirements. Because this engine fits entirely within a single file in under 10KB, it is very easy to install and to include. It contains all of the features necessary for simple projects and is capable of adding useful functionality to your HTML templates. 

**Why are blocks not implemented?**

Template inheritance is done differently by this template engine. There were many reasons for this decision, but most notably: 

1. Complex block structures don't offer good encapsulation of templates by functionality
2. Blocks are complex to implement and would not fit concisely within footprint requirements without concessions. 

Blocks are typically used for managing complex template inheritance structures. Most often, this is done by implementing a _parent_ template with a basic header/sidebar/footer page structure, and additionally a number of _child templates_ that extend this basic layout. The child templates will flesh out the _content_ (or body) within the parent template.  

Blocks are, in fact, a great way of solving this problem. It allows the parent template to contain a single variable that serves as a _placeholder_ for body content to be stored in any number of child templates. Where blocks get complex is when multiple blocks (or placeholders) are used in the parent template. 

Take an example where both the sidebar and the content/body are substituted. You now have different sidebars in any number of child templates, and it is no longer clear which templates need to be modified in order to change the sidebar on a website. Additionally, the child templates do not discose the actual _page structure_ (other than the names/titles of the blocks they contain). If you add content that exists _outside_ of a named block, it is either not rendered, or rendered in a nonstandard way. 

Blocks also encourage strange syntax for blocks without defaults. You must declare an _empty block_ with both opening and closing tags, and default content on a parent template can be overwritten in any number of child templates. If many child templates are used to denote many pages, it can quickly become difficult to ascertain which templates modify which blocks, and what their affects are on the layout. 

As a result, blocks can quickly become a messy solution to a simple problem, particularly when multiple blocks are used in a single parent layout. A future version will likely implement blocks in a more concise way, but for now, the focus is to design a robust template engine using the existing tools.  

# Solution-Driven Tools in Place of Blocks

## 1. **Template Backreferences**

Template backreferences are a powerful tool to solve basic template heirarchies. Namely, parent -> child structures where the child template stores page-specific content. Template backreferences are different than standard templates because they effectively serve as pointers. You may set a template variable as normal, and this variable contains the _name_ of another template. This variable allows one parent template to serve the content of _many_ child templates, depending on which page needs to be rendered. 

Example:

```php
PHP: 
$templates->set("page_content", "memberlist"); 
$templates->render("page_layout"); 

PAGE_LAYOUT.HTML:
[@template:header]
[@template:@page_content]
[@template:footer] 

MEMBERLIST_HTML
<h2>Memberlist</h2>
<div class='members'>
<div class='member'>John</div>
<div class='member'>Sally</div>
...
</div>
```

There are two types of template variables in the above example. Notice the standard [@template:header] and [@template:footer] lines. These are basic, hard-coded template references that will always load the header and footer templates, respectively. 

The template backreferences is where the inheritance magic happens. Notice the `[@template:@page_content` line. Here, it is loading a template based on the name contained in the @page_content variable. Unlike normal template tags (`[@template:header]` or `[@template:footer]`), this special backreference tag can load any number of different templates dynamically, depending on what the @page_content variable is set to (in this case, "memberlist.html").

This allows the memberlist (or any number of templates) to quickly inherit the page structure of the parent template simply by defining an extra template variable (in this case, "page_content") to contain the name of the child template. When rendering, the engine will substitute and render on-the-fly. 

## 2. Events/Listeners

Listeners are highly powerful template hooks that allow dynamically defined functions to be executed at predefined sections within the templates. These are highly useful for sidebar blocks, menus, header links, or various other sections of templates where items must be added dynamically. 

These "listeners" must first be added to your template: 

`[@listen:header_links]`

Then, in your PHP, add an event to "hook" into the listener: 

```php
$templates->add_event("header_link", "add_new_article_link");
function add_new_article_link() {
    return "<a href='index.php?action=new_article'>New Article</a>";
}
```

As you can see in the above example, we've defined a _add_new_article_link_ function that returns the HTML link to be added into the header. We've also added the event using $templates->add_event(), and have bound it directly to the "header_link" listener. As soon as the template engine sees the `[@listen:header_links]` tag, it will execute all events that have been bound to this listener. In this case, it will add your header link. 

The advantage of listeners is in their flexibility. You may add none, or many events to any individual listener. They will be executed in the order they are set. 

**Event/Listener arguments**

Listeners can also accept arguments when setting the events. This may be useful if you need to use the same function for multiple events, but with different parameters to be run on each execution. We will use our menu links again example to demonstrate: 

```php
$templates->add_event("header_link", "add_new_article_link", array("New Article", "index.php?action=new_article"));
$templates->add_event("header_link", "add_new_article_link", array("Unread Posts", "index.php?action=unread"));
$templates->add_event("header_link", "add_new_article_link", array("Log out", "index.php?action=logout"));

function add_new_article_link($text, $link) {
    return "<a href='$link'>$text</a>";
}
```


In this case, we've used the same function to process all of our header links. We have passed an array of arguments as the third argument of the add_event method. All arguments present in this array will be passed to the function we have designated for the event (in this case, _add_new_article_link()_)

_Arrays must be used to pass multiple arguments. However, if you are only setting one argument, you may simply pass a string or integer value instead._

Single argument syntax: 
```php
$templates->add_event([listener_name], [function_to_execute], [argument]); 
```

Multiple arguments: 
```php
$templates->add_event([listener_name], [function_to_execute], array([argument_1], [argument_2], ...);
```

Calling classes: 

Internally, the template engine uses _call_user_func()_ and _call_user_func_array()_. You may call object/class methods the same way that is described in the [PHP callback documentation](https://www.php.net/manual/en/function.call-user-func.php)

# Other Constructs

**Template Variables**

Template variables are basic strings that are substituted when the template engine parses/renders a template. Basic varables: 

```php
PHP: 
$templates->set("title", "Testing Template Engine"); 

$capitals = array(
   "indiana" => "Indianapolis", 
   "texas" => "Austin"
); 

$templates->set("link", "<a href='http://google.com'>Google.com</a>"); 
$templates->set("capitals", $capitals); 
$templates->render("page"); 

HTML (page.html):

[@title] <br /> 
Capital of Indiana: [@capitals:indiana]<br />
Capital of Texas: [@capitals: texas]<br />
Unescaped variable: [$link] 
```
_As you can see, the above example demonstrates basic variables, along with arrays and unescaped variables_. Unescaped variables begin with a **$** symbol instead of an **@** symbol. Use with care, as unescaped variables **do not** sanitize HTML data before rendering! 

**Language Strings**

This template engine has native support for built-in language strings. The lang strings must be within _languages/[locale]/[pack_name].lang.php

* The locale is set when instantiating the engine. This determines which directory the engine will search for language strings. 
* Each language "pack" must be loaded using load_lang(). You may load one, or many. 
* Lang string format: [@lang: string_name]

Example:
 
```php
PHP: 
$templates = new template_engine("english"); 
$templates->load_lang("core");
$templates->render("page"); 

languages/core.lang.php: 
$l = array(); 
$l['title'] = "Title";
$l['app_name'] = "My test application"; 
$l['logout'] = "Log out"; 

page.html: 
[@lang: title] - [@lang:app_name] <br />
[@lang: logout]
```

Note: All language strings are unescaped! 

**Loops**

Loops are a fundamental feature of any template engine that allow the same HTML to be outputted many times within the same template. These are very useful for a number of applications. The official examples provide a very basic "member_list". Another example would be for posts: 

```php
TEMPLATE: postlist.html: 

[@header]
[@loop: posts as post]
    <div class='post'>
    Post title: [@post:title] <br />
    Post content: [@post: content] <br />
    </div>    
[/loop
[@footer]

PHP: 

$posts = array (
    array(
        "title" => "Post 1", 
        "content" => "Content of post #1
        ), 
    array(
         "title" => "Post 2",
         "content" => "Content of our second post
         )
); 

$templates->set("posts", $posts);
$templates->render("postlist"); 
```

The above example will loop through each row in $posts, and will generate the HTML contained inside of the loop. 

**If/Elif/Else Blocks**

Template conditionals are converted to raw PHP, and support rich expressions. All variables must be set as normal template variables: 

```php
PHP: 
$templates->set("true", true); 
$templates->set("false", false); 
$templates->render("page"); 

PAGE.HTML: 
[@if: $true == true]
   We are evaluating TRUE
[@elif: $true == false]
    True != false, so we won't see this. 
[@else]
    Neither evaluated true. Since true == true, this else block won't display. 
[/if]
```

_You may also use [@elseif: expr] instead of [@elif: expr]_ (deprecated syntax)