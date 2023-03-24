# AsteroidsJPMS wiki

## Maven repository
To make the project work with libdgx maven needs to be able to resolve the shaded libgdx jar. This requires that maven has the course repository added as a source. To do this you need to generate a access token and add a settings file to your _.m2/_ folder. The steps for this are explained below:

### Create github access token
To create the github access token go to _settings_:

![image](https://user-images.githubusercontent.com/18546761/225419707-0d38e705-3d46-4a6e-af37-c086a5588af7.png)

Go to  _developer settings_ at the bottom of the page:

![image](https://user-images.githubusercontent.com/18546761/225419818-dcce10c8-618e-40d9-a9b5-62177e545c31.png)

Select _Tokens (Classic)_ in the side bar:

![image](https://user-images.githubusercontent.com/18546761/225419948-7f3e9d3d-ebe1-4515-9116-2db45a5736e8.png)

Then select _Generate new token_ and then _Generate new token (classic)_:

![image](https://user-images.githubusercontent.com/18546761/225420379-7fc2753d-0db2-41cc-8480-94dcced9a1f7.png)

Then give the token a name and select the access rights according to image below:

![image](https://user-images.githubusercontent.com/18546761/225420932-b12e1dd3-092e-418a-9baf-edf5f804bc33.png)

Press _Generate token_ at the bottom of the page and copy the token for the next section.

![image](https://user-images.githubusercontent.com/18546761/225421364-a0daab54-cd62-4b42-880d-c10fd92e00a9.png)


### Add the settings.xml with your access token
Add the _settings.xml_ file to one of the paths depending on your operating system:
* Linux: `$HOME/.m2/settings.xml` or `/home/<username>/.m2/settings.xml`
* Windows: `<main drive>:\Users\<username>\.m2\settings.xml`
* MacOS: `~/.m2/settings.xml` or `/Users/<username>/.m2/settings.xml`

**Replace GITHUB USERNAME and GENERATED TOKEN with your credentials.**

```
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
  http://maven.apache.org/xsd/settings-1.0.0.xsd">

<activeProfiles>
  <activeProfile>github</activeProfile>
</activeProfiles>

<profiles>
  <profile>
    <id>github</id>
    <repositories>
      <repository>
        <id>central</id>
        <url>https://repo1.maven.org/maven2</url>
      </repository>
      <repository>
        <id>github</id>
        <url>https://maven.pkg.github.com/sweat-tek/MavenRepository</url>
        <snapshots>
          <enabled>true</enabled>
        </snapshots>
      </repository>
    </repositories>
  </profile>
</profiles>

<servers>
  <server>
    <id>github</id>
    <username><INSERT GITHUB USERNAME></username>
    <password><INSERT GENERATED TOKEN></password>
  </server>
</servers>

</settings>
```

## Maven error: Compilation error
When you get a maven compilation error make sure to check your JAVA_HOME is set to a Java SDK that is Java 9 or above.