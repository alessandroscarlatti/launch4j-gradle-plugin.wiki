Example syntax:
```
task communityDisributionGuiExe(type: Launch4jExeTemplateTask) {
	resourcesDir = "/release/community/gui"

        // configure the actual launch4j task
	config {
		myCustomProperty = "someCustomValue"
		dependsOn someCustomJarTask
		copyConfigurable = someCustomJarTask.outputs.files
	}
}
```

Properties: https://github.com/alessandroscarlatti/launch4j-gradle-plugin/blob/rewrite_syntax/docs.csv

An exe build with launch4j needs several resource files, such as an icon, splash, manifest, for example.  This task will take an opinionated approach that all of these files should be in a single directory, with conventional names.  However, those files should be able to be overriden by configuration of the actual launch4j task.

Property | Function | Notes
-|-|-
iconPath | |
splashPath | |
manifestPath | |
propertiesPath | |

Configurable via the above, in addition to:

`resourcesDir(String resourceDir)` (plus overloads)