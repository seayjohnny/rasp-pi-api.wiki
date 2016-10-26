## How to Import
1. Go to File -> New -> Import Module
2. Browse to the **rasp-pi-java-api** folder, click **OK**, then click **Finish**.
3. In the **build.gradle** file for your main package, add `compile project(":rasp-pi-java-api")` to the dependencies.
```gradle
dependencies {
	compile fileTree(dir: 'libs', include: ['*.jar'])
	androidTestCompile('com.android.support.test.espresso:espresso-core:2.2.2', {
		exclude group: 'com.android.support', module: 'support-annotations'
	})
	compile 'com.android.support:appcompat-v7:24.2.1'
	compile 'com.android.support:percent:23.3.0'
	testCompile 'junit:junit:4.12'
	
	compile project(":rasp-pi-java-api") // <-- Like this
}
```
## Check Import
To check if the module successfully imported, use: 
```java 
import rasppi.api.*
```
If the IDE shows no errors, then the API is ready to use. Go to How to Use the RaspPiJavaAPI.