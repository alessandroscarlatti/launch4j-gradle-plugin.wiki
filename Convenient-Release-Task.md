## Convenient Release Task

An example release might broken down in the following structure, for example:

* Release task
    * Distribution task
        * Exe build
    * Distribution task
        * Exe build
        * Exe build

Each of these can be built separately, starting with the smallest, the exe build.

Right now, the gradle tasks are:

* [Launch4jExeTemplateTask](https://github.com/alessandroscarlatti/launch4j-gradle-plugin/issues/1)
* [Launch4jDistributionTemplateTask](https://github.com/alessandroscarlatti/launch4j-gradle-plugin/issues/2)
* [ReleaseTemplateTask](https://github.com/alessandroscarlatti/launch4j-gradle-plugin/issues/3)

