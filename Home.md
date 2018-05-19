Welcome to the launch4j-gradle-plugin wiki!

## Build a Convenient Release Task

An example release might broken down in the following structure, for example:

* Release task
    * Distribution task
        * Exe build
    * Distribution task
        * Exe build
        * Exe build

Each of these can be built separately, starting with the smallest, the exe build.

Right now, the gradle tasks are:

* Launch4jExeTemplateTask
* Launch4jDistributionTemplateTask
* ReleaseTemplateTask