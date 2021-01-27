Welcome to the simple-php-templates wiki!

# Goals

* Provide dirt-simple PHP templates that are both powerful and lightweight
* Support basic constructs such as if/else blocks, loops, language variables, events, and template includes
* Includes full template inheritance support
* Includes listeners/events (special hooks that execute functions at predefined locations)
* Fits within a 10KB footprint
* Gracefully handles unset variables and basic errors
* Performs auto-escaping for built-in XSS protection
* Performs at native PHP-speeds (via built-in compiler) 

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

For larger projects (or those using Composer to manage dependencies), larger template engines may be ideal. These engines support features that are are very comprehensive for complex projects. However, these engines are also much heavier. They require much more work to fully implement and have a significantly larger footprint to include. Additionally, syntax is more complex and more difficult to learn. 

This engine is intended for projects that would otherwise avoid using template engines due to footprint or size requirements. Because this engine fits entirely within a single file in under 10KB, it is very easy to install and to include. It contains all of the features necessary for simple projects and is capable of adding useful functionality to your HTML templates. 

**Template Inheritance/Blocks**

Blocks are extremely powerful containers that exist within child templates. These "containers" will be injected/inserted at predefined locations (called yields) within a _parent_ template, allowing the _child template_ to define most of the _data_ on a page. This decouples your pages from the parent template, which can contain high-level theme/structure data for your application/website. 

These are particularly useful for situations when you need basic layout structures (such as the header, footer, and sidebar) to remain the same on every page. In such cases, you may put your basic _layout_ into your parent template, and put your body/dynamic content into your child templates. 

You may now render any child template directly, and it will automatically extend the parent template and parse the result accordingly. 

* You can define as many blocks as you'd desire. Add accompanying [@yield] tags to denote where these blocks should be injected into the parent template. This engine will do all substitutions on-the-fly! 


EXAMPLE: 

```php
PARENT_LAYOUT_PAGE.HTML
[@template:header]
[@yield:body]
[@template:footer]

INNER_PAGE_CONTENT.HTML
[@extend:parent_layout_page]

[@block:body]
<div> Page content goes inside of BODY </div><br />
Will be substituted on-the-fly by the template engine! 
[/block]

PHP: 
// Notice how we are rendering the *child* template. The child template will automatically load the parent template as needed! 
$templates->render("inner_page_content"); 
```

# (Inheritance) Alternative Solution-Driven Tools

Blocks are extremely powerful, but also somewhat complex. This template engine offers several alternatives for handling simpler inheritance. These allow you to quickly and efficiently include elements from multiple templates into your final page render. 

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

The template backreferences is where the inheritance magic happens. Notice the `[@template:@page_content]` line. Here, it is loading a template based on the name contained in the @page_content variable. Unlike normal template tags (`[@template:header]` or `[@template:footer]`), this special backreference tag can load any number of child templates. In this example, we are loading the memberlist.html template. 

Backreferences are powerful because they allow any number of child templates to determine the actual body/content of the page. You may inherit these directly from the main page_layout template, and the engine will always perform these substitutions on-the-fly. 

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

# About

* License: GNU LGPL, Version 3. 
* Version: Beta 2

## Known limitations & Bugs: 

* Dashes or spaces are not yet supported inside of bindings/variables
* No verbose (descriptive) output on highly malformed templates
* (bug) If attempting to access an array variable that is unset, a warning may display 
* (Future) Only one-dimensional dictionary-style arrays are currently supported