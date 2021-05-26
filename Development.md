
**Most Current Build:**  [![](https://jitpack.io/v/the-h-team/ClansPro.svg)](https://jitpack.io/#the-h-team/ClansPro)

**Importing w/ Maven & Gradel**
```XML
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
```
```XML
<dependency>
	    <groupId>com.github.the-h-team</groupId>
	    <artifactId>ClansPro</artifactId>
	    <version>2.0</version>
	</dependency>
```

```GRADLE
	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
```
```GRADLE
	dependencies {
	        implementation 'com.github.the-h-team:ClansPro:2.0'
	}
```