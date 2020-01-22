Modularity is one of the strongest features of any language, instead of spending your time building everything you can rely on other people's modules and only focus on what is important to you.

To allow you to do so, NodeP have 2 different types of modularity built in:
Packages and Extensions.

## Packages
Packages allow you to import any written NodeP code from an external file.
to do so, all you need is to call the `import-package` node with the appropriate file name:
```html
<import-package>path/to/file.extension</import-package>
```
**an important node, is that this will only execute the first node from the file, so if you want to add multiple
elements be sure to use `<begin>`.**
This also means that packages should not be inside of an html page but instead in an external place.

You can see an example of a package inside the [examples folder.](https://github.com/matan1905/NodeP/tree/master/examples/packages)
in fact the argument package might be useful for you.

## Extension
Sometimes you want to add functionality that couldn't be implemented using the basic nodes(or takes too much time).
To solve that, you have extensions!
an extension is a javascript file that will be executed with a special parameter - "nodp"
nodp is an API into the interpreter and have everything you need to add functionality.
through nodp you can call "define_node" and "Define_attribute" which receive a name and a function, and with those you can do as you please.
an example of such usage is in [the example page](https://github.com/matan1905/NodeP/tree/master/examples/extensions)

Here are some useful nodp API's:
- nodp.define_node - receives a name and a function that receives a node that of that type and executes it
- nodp.define_attribute - receives a name and a function that receives a node with that argument and executes the argument
- nodp.get_evaluated_argument - receives a node and a number, returns the number after evaluation
- nodp.get_unevaluated_argument - receives a node and a number, returns the number before evaluation
- nodp.apply_evaluation -receives a node and evaluates it
- nodp.make_string_from_children - evaluates all children and concats the result with everything else to make a single string






