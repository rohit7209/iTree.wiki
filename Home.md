# Welcome to the iTree wiki!
## Installation:
> collect _**iTree.min.js**_ from dist folder and include it in _**index.html**_ before any other script:
`<script src="iTree.min.js"></script>`

## Usage:
### basic:
> // tree json <br/>
> `var treeJSON = {};` <br/>
>
> `container = document.getElementById('container');` <br/>
>
> // creating tree <br/>
> `var tree = new iTree(container1);` <br/>
>
> // drawing tree in the container <br/>
> `tree.draw({}, false);` <br/>

**short hand**
> `new iTree(document.getElementById('container')).draw({}, false)`

creates a basic tree of a root node (tree = {})

![basic root node](http://rohitsharma.xyz/itree/images/basic_root_node.png)

basic tree without node values
> tree = { children: [{}, {}, { children: [{}, {}, {}] }, {}, {}]}

![basic tree without node values](http://rohitsharma.xyz/itree/images/basic_tree_without_values.png)


### register:

**content**

customize node labels:

`content: {`
        `template: `<div style="width:80px; height:80px; background:grey; border-radius:85px"><img src="{{img}}" style="width:100%"/></div>`,`
        `defaultValues: {`
          `name: 'john doe',`
          `phone: '+1 7278518017',`
          `des: 'Developer',`
          `email: 'john@default.com',`
          `website: 'johndoedefault.xyz',`
          `address: 'CXTS, INDIA',`
          `img: 'http://via.placeholder.com/80x80',`
          `t: (e) => 'id:',`
          `id: (id) => id,`
        `}`
      `},`

**editable**
set true to make editable tree