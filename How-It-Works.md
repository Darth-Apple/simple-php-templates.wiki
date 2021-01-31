# Extremely Lightweight Templates

This engine provides one of the smallest template frameworks ever made! 

The essential constructs of larger template engines are all included available. These include blocks/inheritance, template variables, dedicated lang strings/locale management, events/listeners, if/else blocks, foreach loops, autoescaping, and template nesting. It is fully featured, capable of serving as the backbone for complete applications. 

This engine was made possible because it was built directly on top of the PHP language, extending various features already present in the core PHP language. The goal was to provide useful features with simple, clean, and easy-to-use syntax. The result is a powerful and lightweight template engine, currently with a footprint of under 10KB. 

## How it works: 

The backbone of this template engine is its built-in compiler. All templates are fully compiled to raw PHP for near-native performance, and are cached for future use. As a result, no interpretive layer is required, greatly reducing overhead while rendering templates. 

Most expressions can be compiled to relatively simple PHP syntax (loops and if/else statements, for example). Variables are converted to reference a special scope provided by the template engine. Other constructs, such as blocks/yields or listeners, are converted to more complex syntax that generates the hooks and necessary template structures to execute functions and sections selectively. 

### Handling Scope of Compiled Templates

This engine is contained entirely within the template_engine class. Except in cases where parse_raw() is called, the method of execution is a standard require("template_cache_file.php") line, which executes the entire template from start to finish within the scope of the template engine's render() function. Output buffering is implemented to handle cases where the output (to browser) needs to be delayed. Otherwise, simple "echo" statements are implemented to output contents of variables and other constructs. 

Because the cached file is executed inside the template engine, variables need to be implemented in a scope that is accessible to the template_engine::render() function. This is done with two variables: 

* $this->bindings
* $this->events

These two variables contain all variables and events that are set during the standard template preparation process (by your application's PHP). These variables are specifically within the scope of the cached template files. The compiler's job is to design syntax that is specifically optimized to run quickly within the render() function, and will convert all variables to reference $this->bindings during compilation. As such, data is safely encapsulated and the templates cannot access prohibited variables from outside of the template engine's protected scope. 

### Writing the compiler 

There are two fundamental approaches that can be taken for parsing template expressions. The more conventional of which is to use a tokenizer/lexer to generate a detailed, verbose syntax tree prior to compilation. While this strategy is the most commonly used method for larger template engines, it creates a large code overhead that does not easily fit within the size constraints of this engine. 

To work around these limitations, we instead used recursive regular expression callbacks to parse expressions within HTML templates. This allowed us to greatly reduce the engine's footprint while still creating a robust syntax parser. This would not ordinarily be possible in many programming languages (such as Python) because _pure regular expressions_ lack the features necessary to parse complex XML-style syntax trees properly. However, PHP's highly-robust PCRE regex engine has two features that greatly assist and make this style of parsing possible: Negative lookaheads and recursive callbacks. As a result, we can greatly reduce the code footprint required while still creating a reliable parsing engine that can handle complex, nested syntax trees effectively. 

Despite the benefits and reasoning behind this strategy, regex syntax parsers do have some disadvantages, most notably the lack of verbose output for severely malformed template tags. Tokenizers/lexers are able to better understand erroneous unclosed tags, making them arguably more attractive for use within typical XML-style syntax trees. The regex-based approach was a concession that was made to allow highly robust functionality to fit within a very small footprint. Despite its inherent difficulties, this engine has been rigorously developed and crafted to generate robust, reliable, and accurate results. 

**Handling multiple tags use the same syntax**

This engine re-uses basic syntax in order for easy readability and use. As such, there are several tags that look similar. For example: 

* [@value] is a variable
* [@else] is a CONTROL statement

* [@extend:value] is a template extension control statement
* [@yield:value] is a block/inheritance control statement
* [@block:value] CONTENT [/block] is a block container
* [@array:value] is a normal variable
* [@lang:value] is a normal language string

On the surface, all of these use the same syntax. The compiler can parse these separately by parsing the _most specific_ tags first. Special @yield, @block, @lang, @extend, and @else tags are parsed _before_ more generic array variables and similar tags. This interal order-of-operations ensures that the syntax does not clash at the compiler level. 

**Handling Loops**

Loops are converted to relatively simple, fast native PHP syntax. The compiler first matches a loop block that has proper opening and closing tags, and uses preg_replace_callback() functions to replace the loop's contents with its internal, compiled PHP. 

Within the callback, two critical arguments are present. Let's examine the loop's signature: 

[@loop: array as value]
    content... [@value:somekey]
[/loop]

The outer preg_replace_callback() matches the _entire_ loop. The inner function is responsible for replacing [@value:key] variables _inside_ of the loop. These must be converted separately from other variables in the template. This is because normal template variables reference $this->bindings directly. Loops "unroll" the array directly into local variables, resulting in different syntax directly within the loops. 

The entire loop will compile to: 

```php
<?php foreach($this->get_var('array', 'bindings') as $value): ?>
   content... <?php echo htmlspecialchars($value['somekey']); ?>
<?php endforeach; ?>
```

Nested loops are supported, and will be matched appropriately by the callback functions. 

**Conditionals (If/Else statements)**

Conditional statements are parsed similarly to loops. A preg_replace_callback() is used to match an individual if, elseif/elif, or else block (starting at the opening control statement, and ending at either the [/if] tag or the next control statement). This block is then passed to an internal callback function. 

The compiler separates the control statement ("if", "elif", "elseif", "else") and converts them to corresponding PHP-compatible keywords. The expression itself ($value=="steve") is then separated and passed to an internal format_expressions() function that replaces PHP variables with references to $this->bindings. 

Once the expression is formatted, the final if statement is assembled. The result of a basic if statement will compile to: 

```php
Outside if <br />
<?php if ($this->get_var('name', 'bindings') == "steve"): ?>
    Inside IF block <br />
<?php if ($this->get_var('name', 'bindings') == "cassie"): ?>
    Inside ELSEIF block. 
<?php else: ?>
    Inside ELSE block. 
<?php endif; ?>
```

**Converting Standard Variables**

Variables are converted internally to simple PHP echo statements. These statements must reference $this->bindings (an in-scope variable containing the key=> value pairs for all set template vars). 

When error suppression is off, variables are parsed as follows: 
```php
<?php echo htmlspecialchars($this->bindings['variable_name']); ?>
```

This is a very simple conversion that allows substitutions at near-native speed. However, this line would generate a PHP notice if the binding is unset. When warning suppression is _enabled_, this statement is instead converted to: 

```php
<?php echo htmlspecialchars($this->get_var('variable', 'bindings')); ?>
```

$this->get_var checks if the variable exists before returning it. This prevents unwanted PHP notices on unset variables. 

**Template Substitutions (Includes)**

Basic template includes are one of the fundamental building blocks of any functional template engine. They allow headers, sidebars, footers, and various other sections to exist in their own templates. You may include them with a simple [@template:header] or [@template:name] tag. 

These are internally converted to simple PHP render() statements. 

```php
template contents....
<?php echo $this->render("header", true); ?>
```

Back references are compiled similarly. Instead of hardcoding the template name, it fetches the result from $this->bindings. Backreferences are denoted with [@template:@var_name] tags. @var_name contains the name of the template that is to be rendered, and can be set like any normal template variable. 

```php
<?php echo $this->render(preg_replace("/[^a-zA-Z0-9]/","",$this->bindings['var_name']),true); ?>
```

## Template Cache

Compilation is an expensive step. It must be performed on each "cold boot" load of a template or page, and templates cannot be rendered without first compiling. Although this slows page loads, this penalty only applies to the first page load. This engine automatically saves the results of the compilation step into the templates/cache folder. As a result, subsequent template loads can be parsed at native-speed with very little performance overhead. 

Caches are ALWAYS up-to-date. If the engine detects any modifications to the host file, it will automatically re-cache the template. No further action is necessary. 

**Does it ever make sense to disable the cache?**

Because the cache step occurs in the background and greatly reduces overhead, it is recommended to leave the cache enabled. Additionally, the cache files will always be up to date. Even on development systems, the cache is reliable and is unlikely to cause issues. 

## What is the difference between Parse() and Render()

* Parse() RETURNS the results of the template parsing process. 
* Render() echos the FINAL result out to the browser. 

Use **render()** if you are rendering the final page and are ready to send the output to the user. Use parse() if you are attempting to process intermediate templates before the final output of the page. 

_Note that in most cases, parse() is unnecessary_. You can use [@template:template_name] directly within any template to immediately load it and parse it at predefined locations of your choosing. Parsing templates may be useful for some instances, but these templates will generally need to be set into normal variables afterwards in order to be rendered. This functionality is largely replaced by [@template:name] and [@template:@pointer] tags. 

**What is parse_raw()**

If your template is _not stored within a file_, parse_raw() will allow the _contents_ of the template to be passed instead of its file name. This may be useful for certain cases where a template is preprocessed and modified, or for situations when it is generated entirely on-the-fly. Note that parse_raw() does not cache results, so the compilation step will have to be performed on each render. 

**Handling output buffering**

Ordinarily, results are echoed directly to the browser as the templates are parsed. There are situations where we might need to echo the results at nonstandard locations or at a different time. To handle this, we render with "silent mode," which creates a PHP output buffer using ob_start() and ob_get_clean() functions. This fetches all echoed statements and flushes them to a variable rather than outputting to the browser. These are used internally for most template substitutions, along with the parse_raw() and parse() functions.  

## How does the inheritance/block system work? 

Blocks were somewhat complex to implement due to the recursive nature of the render() function. Internally, the compiler must look for three constructs: 

* [@extend:parent_template] tag - tells the engine which template we are inheriting from
* [@block:name] and corresponding [/block] tags
* [@yield:name] tags - tells the engine where to insert blocks in the parent template. 

These constructs are all compiled separately into vanilla PHP to allow fast evaluation. 

When approaching blocks and extensions, the engine first looks for the [@extend:parent_name] tag within the child template. This is compiled to a special $this->render() statement with special parameters, which enables the engine to load the parent template on-the-fly. The engine must also enclose all _block boundaries_, which allow blocks to be selectively executed as needed by the parent template. Because of slight additional overhead, block boundaries are ONLY compiled if the template is an extended template. 

Block boundaries are somewhat more complex in their implementation, but are essentially special _if statements_ that enclose all template content. Any data that is NOT in a block is enclosed in a **__main__** if statement, and only executes if it is _not being called from a parent template._ Blocks, on the other hand, are enclosed in special if statements that only execute if the parent template passes a specific argument to match the block. 

### Rendering a compiled block/inheritance template

The render function always calls the child template first. In other words, if you have a page called "memberlist" that extends "two-column-layout", you will call $templates->render("memberlist"), and the engine will automatically insert it into "two-column-layout"

The render then loads the compiled PHP file, which begins with the compiled [@extend] tag. When this tag is encountered, the engine jumps into a recursive mode and calls the parent template that is denoted. The _child_ passes its own template name before passing execution off to the parent. This allows the parent function to "know" which template contains the corresponding blocks, and will look for this child template when filling its own [@yield] blocks. 

The parent template then renders as normal. It looks for [@yield:name] blocks to denote locations for block content. If a [@yield:block_name] block is found, it _jumps back to the child template_, calls the render() function again, and gives it a special _$tpl_block_ parameter that denotes _which block_ should be executed. 

In other words, execution is returned back to the child template where it began, but this time, the render function was called with different parameters. The _child render()_ returns _only the denoted block_, which is sent back to the parent template and echoed into the output stream. The render then continues as normal in the parent template, and any subsequent @yield blocks are sent back to the child template to render other blocks. 

* Any content that is NOT within a block in the CHILD template _will not be executed_. 
* Some template engines allow for default/placeholder content in parent template blocks. This engine omits this functionality for simplicity. 

## How Events Work

Events are highly powerful template hooks that can execute functions at predefined locations of your choosing. To create a new listener, add the following into one of your templates: 

```php
TEMPLATE: 
[@listen:menu_links]

PHP: 
$templates->add_event("menu_links", "add_menu_link"); 

function add_menu_link() {
    return "<a href='#'>my menu link</a>";
}
```

Arguments can also be passed, if desired

```php
$args = array("index.php", "my menu link"); 
$templates->add_event("menu_links", "add_menu_link"); 

function add_menu_link($link, $text) {
    return "<a href='$link'>$text</a>";
}
```

Events are kept within a special $events variable in the template object. Each listener has a top-level key in the events array, which in-turn has a list of all events that correspond to this listener.  

$events['menu_links'] = array(event1, event2, ...); 

This array contains the names of all functions/events that have been added to this listener. These events also contain any arguments (if present) that have been added. 

When the [@listen:name] tag is encountered in the template, it unpacks the list of events that correspond to this listener, and executes the function denoted by each event. Any output that is **returned** within the event function is sent back to the template engine and inserted into the template. 

Events are particularly useful for menu links, header items, sidebar blocks, other other sections of the page where multiple items need to be added dynamically. These allow template content to be added or removed by your PHP application without modifying templates directly. 

**Tip:** if you want to store your event HTML in templates of your own, you may create HTML templates that correspond to the output that you wish your event to return. You can use the $templates->parse() function to directly parse this template without echoing/sending to the browser. 

## Putting it together: 

An example template is shown below, using several of the constructs present in basic templates. The compiler will use regular expression callbacks to internally replace each construct with its PHP equivalents. 

```html
[@template:header]
<h3>[@title]</h3>
[@template:sidebar]
<div class='content-2col'>
    [@if: $displayposts == true]
        [@loop: nodes as node]
                <div class='feed-box'>
                <div class='feed-header titlearea'>
                        <a href='?action=view&id=[@node:nodeID]' class='titlelink'>[@node:title] </a>
                        <div class='author-date-area'>
                        Posted on <href='#' class='authorlink'>[@node:date]</a> by 
                        <a href='#' class='authorlink'>[@node:username]</a>
                </div>
                </div>
                <div class='feed-box-content'>
                        [$node:preview]
                </div>
                </div>
        [/loop]
    [@else]     
        <div> Sorry, but viewing posts is disabled. Please try again later. </div>
    [/if]
    
    [@listen:below_posts]
    [$articles_pagination]
</div>
[@template:footer]
```

**The above HTML template compiles to raw, fast, inline PHP:**

```php
<?php echo $this->render("header", true); ?>
<h3><?php echo htmlspecialchars($this->get_var('title','bindings')); ?></h3>
<?php echo $this->render("sidebar", true); ?>
<div class='content-2col'>
    <?php if ($this->bindings["displayposts"] == true): ?>
        <?php foreach($this->get_var('nodes','bindings') as $node): ?> 
                <div class='feed-box'>
                <div class='feed-header titlearea'>
                        <a href='?action=view&id=<?php echo htmlspecialchars($node['nodeID']); ?>' class='titlelink'><?php echo htmlspecialchars($node['title']); ?> </a>
                        <div class='author-date-area'>
                        Posted on <href='#' class='authorlink'><?php echo htmlspecialchars($node['date']); ?></a> by 
                        <a href='#' class='authorlink'><?php echo htmlspecialchars($node['username']); ?></a>
                </div>
                </div>
                <div class='feed-box-content'>
                        <?php echo $node['preview']; ?>
                </div>
                </div>
         <?php endforeach; ?>
    <?php else: ?> 
        <div> Sorry, but viewing posts is disabled. Please try again later. </div>
    <?php endif; ?>
   
    <?php $this->call_events("below_posts"); ?>
    <?php echo $this->get_var('articles_pagination','bindings'); ?>
</div>
<?php echo $this->render("footer", true); ?>
```

As can be seen above, the difficult work of abstracting this functionality has been hidden entirely behind the compiler. Special care has been taken to use _inline_ structures as much as possible, reducing overhead from function calls to a bare minimum. This keyboard splatter is entirely managed internally, leaving very simple, easy to read syntax for the base HTML templates for the developer. 

## About

* License: LGPL, version 3
* Version: Beta (Version 2) 
 





