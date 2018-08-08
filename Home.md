Node generator
----
Node generator is command line tool to generate Node-RED node modules from a number of different sources including Swagger specification and function node's source.
Using this tool, node developers can dramatically reduce their time to implement Node-RED node modules.

## Use cases
Node-RED is useful for rapid development without coding using existing nodes on flow library.
On the other hand, once Node-RED users develop their original nodes to realize custom processing, JavaScript and HTML coding will be time consuming task.
To solve the problem, Node generator generates original node without coding and packages it.
There are four types of use case for Node generator.

#### (1) Connection to cloud services
http request node can easily connect to cloud services via REST API. 
But in terms of marketing, original node for the cloud services will be effective to increase the number of users because specific node properties, node information and documents will contribute to usability.
In general, cloud service providers publish swagger definition with REST API for users to test it on Swagger UI.
Node generator uses the swagger definition to create nodes for connection to cloud service.
Therefore, cloud service providers are able to release their original nodes without node development cost.

#### (2) Reuse of function node as original node
Node-RED users use function node to write simple handling with JavaScript code.
But sometimes they tend to add many JavaScript codes into function node when they gradually improve their flow with try and error style development.
If this function node has fundamental functionality, reuse of the function node for other Node-RED users will be the best decision because other users don't need to create same functionality and are able to concentrate on the development of their other flow.
In this case, Node generator supports development of original node from existing function node.

#### (3) Reuse of subflow as original node (future functionality)
In terms of reuse, the unit of subflow is suitable for sharing with other Node-RED users.
In the future, Node generator will support functionality for creating original node from subflow.
Node-RED users can encapsulate their flow as original nodes.
For example, both template node which has authentication header and http request node which has URL is a typical pair which a lot of Node-RED users use to connect to cloud services.
Node generator can generate original nodes from subflow which has the flow. And they can easily share them with other Node-RED users via npm repository.

#### (4) Connection to devices (future functionality)
Web of Things (WoT) is standard specification to connect IoT devices.
Node generator will support Web of Things description to create original nodes.
Currently, there are [a slide](https://github.com/w3c/wot/blob/master/plugfest/2018-bundang/images/Plugfest-Bundang-WoT.pdf) and [screenshot](https://github.com/w3c/wot/blob/master/plugfest/2018-bundang/result-hitachi.md) of the prototype implementation on GitHub.

## Generated files which node package contains

    - node.js
    - node.html
    - icons
       |-icon.png
    - package.json
    - README.md
    - LICENSE
    - test
       |-node_spec.js
    - locales
       \-en-US
          \-node.json
       \-ja
          \-node.json
       \-zh-CN
          \-node.json
       \-de-DE
          \-node.json

- JavaScript file
- HTML file
- Icon file
- package.json
- README.md
- LICENSE
- Test case templates
- Message catalogs

## How to use Node generator
Current version of node generator supports function node and Swagger definition as source file.
Simply, node generator command, node-red-nodegen converts to node the file which is specified in argument of command as follows.

    node-red-nodegen \<source file\> -> The command tool outputs the node from the source file

This documentation explains details of method to create node from two types of source file.

 - [How to create node from Swagger definition](#how-to-create-node-from-swagger-definition)
 - [How to create node from function node](#how-to-create-node-from-function-node)

<a name="how-to-create-node-from-swagger-definition"></a>
## How to create node from Swagger definition

#### Module name
Node generator uses "node-red-contrib-" as default prefix of module name.
Therefore, module name is "node-red-contrib-lower-case" when node name is "lower-case".
If you want to change the default module name, you can specify module name using --module or --prefix option.

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --module node-red-node-lower-case
    node-red-nodegen ~/.node-red/lib/function/lower-case.js --prefix node-red-node

#### Node name
In the case of function node, node name in function node is used as generated node's name.
If you want to change the default name, you can set node name using --name option.

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --name new-node-name

#### Version
As the default, the version of module is always "0.0.1".
When you update the version of module, you need to specify --version option.
Especially, when you publish the generated node on npm repository in the second time, the version option is specified to update the version of module.

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --version 0.0.2

#### Keywords
--keywords is useful option for keywords of module on npm repository.
On npmjs.com website, visitors will search the module using the keywords.
For example, if you want use "lower-case" as a keyword, you can specify the word using --keywords option.
As the default, node generator uses "node-red-nodegen" as keyword.

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --keywords lower-case  

To add more than two keywords, you can also use comma separated keywords.

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --keywords lower-case,function

When "--keywords node-red" is specified, your node will be registered on flow library and you can install the node via Node-RED flow editor.

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --keywords lower-case,function,node-red

#### Category
On palette of Node-RED flow editor, generated node is in function category as the default. To change the category or use product name, you can use --category option.
For example, the generated node which the following command outputs will be in "analysis" category on Node-RED flow editor.

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --category analysis

#### Node icon
Currently, node generator doesn't support --icon option to specify icon file for generated node.
Therefore, you need to change icon file manually.
(--icon option will be supported in the future version of node generator)
Because the default icon file is in "icons/icon.png", you need to overwrite the icon file.

    mv new-icon.png node-red-contrib-lower-case/icons/icon.png

As official documentation, icon should be white on a transparent background.
And icon size should be 20 x 30.

#### Node color
Current version of node generator doesn't also support --color option to specify color generated node.
Because of that, you need to modify color setting of generated node manually.
(--color option will be supported in the future version of node generator)

    vi node-red-contrib-lower-case/node.html

```html:
<script type="text/javascript">
    RED.nodes.registerType('lower-case',{
        color:"#C0DEED",
        category: 'function',
        defaults: {
            name: {value:""},
        },
        inputs:1,
        outputs: 1,
        icon: "icon.png",
        label: function() {
            return this.name || 'lower-case';
        }
    });
</script>
```

"RED.nodes.registerType()" has color setting, "color:"#C0DEED"".
To change the node's color, you need to change "#C0DEED" to other hexadecimal numbers which represent node's color.

#### Node's information in info tab


#### README
To describe details of node, you need to write documentation in README.md file.
The documentation will be used in npmjs web site if you publish your node on npmjs repository.
Because node generator outputs template of README.md, you just modify the file.

    vi node-red-contrib-lower-case/README.md

```
node-red-contrib-lower-case
=====================

Node-RED node for lower case

Install
-------

Run the following command in your Node-RED user directory - typically `~/.node-red`

        npm install node-red-contrib-lower-case
```

#### Test cases
Test cases are the most important to maintain the quality of generated node in production use.
Node generator outputs template file of test cases into the file, "test/node_spec.js" under generated directory.
You need to modify two lines, (1) and (2) in the test case file.

    vi node-red-contrib-lower-case/test/node_spec.js

```JavaScript:
    it('should have payload', function (done) {
        var flow = [
            { id: "n1", type: "lower-case", name: "lower-case", wires: [["n2"]] },
            { id: "n2", type: "helper" }
        ];
        helper.load(node, flow, function () {
            var n2 = helper.getNode("n2");
            var n1 = helper.getNode("n1");
            n2.on("input", function (msg) {
                msg.should.have.property('payload', 'abcd'); // (2) define output message
                done();
            });
            n1.receive({ payload: "AbCd" }); // (1) define input message
        });
    });
```

In this example, the generated node converts upper case characters to lower case characters.
Therefore, input message is "AbCd" and output message is "abcd".
You can run the test cases using "npm test" command under the generated directory.

    cd node-red-contrib-lower-case
    npm install
    npm test

#### Message catalogs
As default, Node generator outputs template files of English, Japanese and Chinese languages.
You can add these language messages of parameters into the files.

vi node-red-contrib-swagger-petstore/locales/ja
```
{
    "SwaggerPetstore": {
        "label": {
            "service": "サービス",
            "method": "メソッド",
            "host": "ホスト",
            "header": "ヘッダ",
            "value": "値",
            "isQuery": "クエリ"
        },
        "status": {
            "requesting": "要求中"
        },
        "parameters": {
            "addPet": "addPet",
            "body": "body",
            "updatePet": "updatePet",
            "findPetsByStatus": "findPetsByStatus",
            ...
            "optionalParameters": "任意項目"
        }
    }
}
```

If your node doesn't support some languages, you can delete the language directory.
(For example, delete "zh-CN" directory, if you don't want to use messages in Chinese language)

<a name="how-to-create-node-from-function-node"></a>
## How to create node from function node
After writing JavaScript code in function node, you can export the JavaScript code as js file using "Save to Library..." menu in function node.
Because node generator uses function node name as generated node's name, it's better to input node name before exporting the function node.
Node-RED saves the js file to the directory, "<Home directory>/.node-red/lib/functions/".
Therefore, you need to specify the directory and file path as the argument of command line.

(1) Export function node as js file

![Export function node](https://raw.githubusercontent.com/node-red/node-red-nodegen/master/docs/library.png)

(2) Generate node using node-red-nodegen command

    node-red-nodegen ~/.node-red/lib/function/lower-case.js

Node developer typically imports generated node to pallet of Node-RED flow editor using the additional procedures.

(3) Change directory to generated node's directory

    cd node-red-contrib-lower-case

(4) Prepare symbolic link

    sudo npm link

(5) Change directory to Node-RED home directory (Typically, Node-RED home directory is ".node-red" under home directory)

    cd ~/.node-red

(6) Create symbolic link

    npm link node-red-contrib-lower-case

(7) Start Node-RED

    node-red

After starting Node-RED, you can see generated node on palette of Node-RED flow editor.
If you want to customize generated node, the following instructions will be helpful.

#### Module name
Node generator uses "node-red-contrib-" as default prefix of module name.
Therefore, module name is "node-red-contrib-lower-case" when node name is "lower-case".
If you want to change the default module name, you can specify module name using --module or --prefix option.

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --module node-red-node-lower-case
    node-red-nodegen ~/.node-red/lib/function/lower-case.js --prefix node-red-node

#### Node name
In the case of function node, node name in function node is used as generated node's name.
If you want to change the default name, you can set node name using --name option.

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --name new-node-name

#### Version
As the default, the version of module is always "0.0.1".
When you update the version of module, you need to specify --version option.
Especially, when you publish the generated node on npm repository in the second time, the version option is specified to update the version of module.

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --version 0.0.2

#### Keywords
--keywords is useful option for keywords of module on npm repository.
On npmjs.com website, visitors will search the module using the keywords.
For example, if you want use "lower-case" as a keyword, you can specify the word using --keywords option.
As the default, node generator uses "node-red-nodegen" as keyword.

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --keywords lower-case  

To add more than two keywords, you can also use comma separated keywords.

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --keywords lower-case,function

When "--keywords node-red" is specified, your node will be registered on flow library and you can install the node via Node-RED flow editor.

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --keywords lower-case,function,node-red

#### Category
On palette of Node-RED flow editor, generated node is in function category as the default. To change the category or use product name, you can use --category option.
For example, the generated node which the following command outputs will be in "analysis" category on Node-RED flow editor.

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --category analysis

#### Node icon
Currently, node generator doesn't support --icon option to specify icon file for generated node.
Therefore, you need to change icon file manually.
(--icon option will be supported in the future version of node generator)
Because the default icon file is in "icons/icon.png", you need to overwrite the icon file.

    mv new-icon.png node-red-contrib-lower-case/icons/icon.png

As official documentation, icon should be white on a transparent background.
And icon size should be 20 x 30.

#### Node color
Current version of node generator doesn't also support --color option to specify color generated node.
Because of that, you need to modify color setting of generated node manually.
(--color option will be supported in the future version of node generator)

    vi node-red-contrib-lower-case/node.html

```html:
<script type="text/javascript">
    RED.nodes.registerType('lower-case',{
        color:"#C0DEED",
        category: 'function',
        defaults: {
            name: {value:""},
        },
        inputs:1,
        outputs: 1,
        icon: "icon.png",
        label: function() {
            return this.name || 'lower-case';
        }
    });
</script>
```

"RED.nodes.registerType()" has color setting, "color:"#C0DEED"".
To change the node's color, you need to change "#C0DEED" to other hexadecimal numbers which represent node's color.

#### Node's information in info tab
Node generator outputs template of node information into node.html file.
You need to modify the template along with your node.
(Node developer will be able to use node description property to use node information in the future version of Node-RED and node generator)

    vi node-red-contrib-lower-case/node.html

```html:
<script type="text/x-red" data-help-name="lower-case">
    <p>Summary of the node.</p>
    <h3>Inputs</h3>
    <dl class="message-properties">
       <dt>payload<span class="property-type">object</span></dt>
       <dd>Explanation of payload.</dd>
       <dt class="optional">topic <span class="property-type">string</span></dt>
       <dd>Explanation of topic.</dd>
    </dl>
    <h3>Outputs</h3>
    <dl class="message-properties">
        <dt>payload<span class="property-type">object</span></dt>
        <dd>Explanation of payload.</dd>
        <dt class="optional">topic<span class="property-type">string</span></dt>
        <dd>Explanation of topic.</dd>
    </dl>
    <h3>Details</h3>
    <p>Explanation of the details.</p>
    <p><b>Note</b>: Note of the node.</p>
</script>
```

In the template, there are summary of node and three sections. Inputs section has properties information of inputted messages. Outputs section has properties explanation of outputted messages. Details section will contain additional information of the generated node.

#### README
To describe details of node, you need to write documentation in README.md file.
The documentation will be used in npmjs web site if you publish your node on npmjs repository.
Because node generator outputs template of README.md, you just modify the file.

    vi node-red-contrib-lower-case/README.md

```
node-red-contrib-lower-case
=====================

Node-RED node for lower case

Install
-------

Run the following command in your Node-RED user directory - typically `~/.node-red`

        npm install node-red-contrib-lower-case
```

#### Test cases
Test cases are the most important to maintain the quality of generated node in production use.
Node generator outputs template file of test cases into the file, "test/node_spec.js" under generated directory.
You need to modify two lines, (1) and (2) in the test case file.

    vi node-red-contrib-lower-case/test/node_spec.js

```JavaScript:
    it('should have payload', function (done) {
        var flow = [
            { id: "n1", type: "lower-case", name: "lower-case", wires: [["n2"]] },
            { id: "n2", type: "helper" }
        ];
        helper.load(node, flow, function () {
            var n2 = helper.getNode("n2");
            var n1 = helper.getNode("n1");
            n2.on("input", function (msg) {
                msg.should.have.property('payload', 'abcd'); // (2) define output message
                done();
            });
            n1.receive({ payload: "AbCd" }); // (1) define input message
        });
    });
```

In this example, the generated node converts upper case characters to lower case characters.
Therefore, input message is "AbCd" and output message is "abcd".
You can run the test cases using "npm test" command under the generated directory.

    cd node-red-contrib-lower-case
    npm install
    npm test