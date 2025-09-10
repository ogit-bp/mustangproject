
Mustangproject
=====

Source code repository for the [Mustang project](http://www.mustangproject.org/) open source java PDF invoice metadata library in ZUGFeRD format.

Build
-----

These are the recommended dependencies for the project: 

 - OpenJDK 21.0.2 2024-01-16
 - Apache Maven 3.9.6

The maven project `library` was modified to produce a shaded JAR, which contains all dependencies.
Some dependencies are relocated to avoid conflicts with other libraries.
Relocations are defined in the `pom.xml` file.
These paths are relocated:

 - com.fasterxml.jackson
 - org.apache.xmlgraphics
 - jakarta.xml.bind
 - org.glassfish.jaxb
 - org.apache.pdfbox
 - org.dom4
 - org.xmlunit

To build the project, clone the repository and run:

```shell
cd .\library\
mvn clean package
``` 

This will run the tests, build the project artifacts, and install the artifacts to the local 
cache. After that the mustang library JAR can be used.

New Release
-----
If a new release of the library is released, the fork needs to be synced with the original repository.
After that, a new release branch needs to be created based on the main branch.

```shell
git checkout main
git pull origin main
git checkout -b releases/[lastest release]-relocated-dependencies
```

The release branch needs to be hard reset to the latest commit of the original repositories release branch.
```shell
git reset --hard [last commit hash of original release branch]
```

At last the `pom.xml` file in the `library` module
needs to be modified to relocate the dependencies as described above and the version needs to be updated.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.5.3</version>
    <configuration>
        <shadedArtifactAttached>true</shadedArtifactAttached>
        <createDependencyReducedPom>false</createDependencyReducedPom>
        <filters>
            <filter>
                <artifact>*:*</artifact>
                <excludes>
                    <exclude>META-INF/*.SF</exclude>
                    <exclude>META-INF/*.DSA</exclude>
                    <exclude>META-INF/*.RSA</exclude>
                </excludes>
            </filter>
        </filters>

        <artifactSet>
            <excludes>
                <!-- keep logging APIs external -->
                <exclude>org.slf4j:*</exclude>
                <!-- keep test libs external -->
                <exclude>junit:*</exclude>
                <exclude>org.junit.jupiter:*</exclude>
            </excludes>
        </artifactSet>

        <!-- *** RELOCATION RULES *** -->
        <relocations>
            <!-- relocate all dependencies that might be used elsewhere in the same JVM -->
            <relocation>
                <pattern>com.fasterxml.jackson</pattern>
                <shadedPattern>org.mustangproject.shaded.com.fasterxml.jackson</shadedPattern>
            </relocation>
            <relocation>
                <pattern>org.apache.xmlgraphics</pattern>
                <shadedPattern>org.mustangproject.shaded.org.apache.xmlgraphics</shadedPattern>
            </relocation>
            <relocation>
                <pattern>jakarta.xml.bind</pattern>
                <shadedPattern>org.mustangproject.shaded.jakarta.xml.bind</shadedPattern>
            </relocation>
            <relocation>
                <pattern>org.glassfish.jaxb</pattern>
                <shadedPattern>org.mustangproject.shaded.org.glassfish.jaxb</shadedPattern>
            </relocation>
            <relocation>
                <pattern>org.apache.pdfbox</pattern>
                <shadedPattern>org.mustangproject.shaded.org.apache.pdfbox</shadedPattern>
            </relocation>
            <relocation>
                <pattern>org.dom4</pattern>
                <shadedPattern>org.mustangproject.shaded.org.dom4</shadedPattern>
            </relocation>
            <relocation>
                <pattern>org.xmlunit</pattern>
                <shadedPattern>org.mustangproject.shaded.org.xmlunit</shadedPattern>
            </relocation>
        </relocations>
    </configuration>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```
            
After that, the new release can be built and published.
All changes need to be committed and pushed to the remote repository.

```shell
git add .
git commit -m "Relocated dependencies for release [latest release]"
git push origin releases/[latest release]-relocated-dependencies
```

License
-----

Subject to the [Apache-2.0 license](http://www.apache.org/licenses/LICENSE-2.0.html).
