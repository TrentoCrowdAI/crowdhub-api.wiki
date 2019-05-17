Project structure:
```
src
├── blocks
│   ├── do-publish
│   │   └── platforms
│   │       ├── amt
│   │       │   └── render
│   │       ├── f8
│   │       │   └── render
│   │       │       └── resources
│   │       └── toloka
│   │           └── render
│   │               └── resources
│   ├── do-wait
│   │   └── platforms
│   │       ├── f8
│   │       └── toloka
│   └── lambda
├── config
├── controllers
├── dao
├── db
├── delegates
├── platform-api
│   ├── f8
│   └── toloka
└── utils
```

Above will be analyzed each folder specifying its contents.

* ```src/blocks```:

  This folder contains the definition of each block that could be inserted in a workflow design. The index.js file exports the list of blocks available, simply loading the index.js from each block folder.
By default we have three different types of block:
  * do-publish: its role is publishing a job to the specified crowdsourcing platform and starting it. 
  * do-wait: its role is, every tot minutes, check if a specified crowdsourcing job, previously started on a platform, has finished and collect the results. 
  * lambda: this block permits to execute custom javascript code which could elaborate the input obtained from the previous block.

  refs: [How to add a new block](https://github.com/TrentoCrowdAI/servant-api/wiki/How-to-add-new-Blocks)

* ```src/config```:

  This folder contains the configuration of all the project. In the index.js file some ENV variables are mapped to an object in order to access them easily from the project's code.