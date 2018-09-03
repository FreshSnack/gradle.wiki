gradle下载jar

```gradle
apply plugin: 'java'


repositories {
    mavenCentral()
}


dependencies {
    compile  "javax.servlet:javax.servlet-api:3.1-b07"
    compile  "org.slf4j:slf4j-log4j12:1.7.5"  
    compile  "org.slf4j:slf4j-jdk14:1.7.5"
}


task copyJars(type: Copy) {
  from configurations.compile
  into 'libs' // 目标位置
}
```

maven repository
```gradle

repositories {
    mavenLocal()
    maven { url 'http://maven.oschina.net/content/groups/public/' }
    maven { url 'http://uk.maven.org/maven2/' }
    maven { url 'http://maven.aliyun.com/nexus/content/groups/public/' }
    maven { url 'https://repo.spring.io/libs-snapshot/' }
    mavenCentral()
}
```