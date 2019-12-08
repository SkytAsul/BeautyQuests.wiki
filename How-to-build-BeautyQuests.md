# How to build the plugin?
Building the plugin by yourself may be useful if you want to make changes to the code that will stay private. Here is how to do so.

***

## First step: downloading sources
Firstly, you'll need to download the sources on your computer. For this, download the ZIP file [from here](https://github.com/SkytAsul/BeautyQuests/archive/master.zip) or clone the Git repository with this link: `https://github.com/SkytAsul/BeautyQuests.git`.

***

## Second step: setup maven project
There is a lot of tutorials on how to do that on the Web, so I will not explain everything. Just now that BeautyQuests is a project with _modules_: it means that the core, the distribution and the NMS modules have separated pom.xml files (and a parent one). Please pay attention to that.

***

## Third step: Manage unused libraries
BeautyQuests has a lot of integrations, and some of them are premium plugins or do not have maven repositories.
### pom.xml manipulation
The workaround used to implement those integrations in the code is to force maven to use local files (see [core/pom.xml](https://github.com/SkytAsul/BeautyQuests/blob/4b6b669b0a19dff6e4d87b8b1193286111d932a7/core/pom.xml#L99), after the line "Local JARs". If you want to use one of those, you'll have to create a folder names _jars_ at this place: `BeautyQuests/core/jars`, in which you will copy the files you need. After that, remove the sections concerning JARs you don't need/have in _core/pom.xml_.
### Code manipulation
Each dependency has an associated class file, in the package `fr.skytasul.quests.utils.compatibility`, usually named after the name of the plugin. You can delete every classes that are no longer used after deleting their corresponding section from _core/pom.xml_. After that, go to [fr.skytasul.quests.utils.compatibility.Dependencies](https://github.com/SkytAsul/BeautyQuests/blob/4b6b669b0a19dff6e4d87b8b1193286111d932a7/core/src/main/java/fr/skytasul/quests/utils/compatibility/Dependencies.java) and delete each piece of code corresponding to previously removed dependencies.

***
## Finale step: Building!
Now you can finally build the plugin! I personally recommend `mvn clean package`, but you can use the _install_ goal as well if you want to use BeautyQuests' API in your own plugins.