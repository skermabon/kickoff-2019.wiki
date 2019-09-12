How I create this project backend with micronaut.

# Needed
* JDK 8
* Apache Maven 3.6
* GraalVM 19.1

# Create project

I create the Quarkus project modules

`mkdir api`

`cd api`

`mvn io.quarkus:quarkus-maven-plugin:0.21.1:create -DprojectGroupId=org.talend.kickoff.qk -DprojectArtifactId=api -DclassName="org.talend.kickoff.qk.api.Application" -Dpath="/api"`

`cd ..`

`mkdir comicbook`

`cd comicbook`

`mvn io.quarkus:quarkus-maven-plugin:0.21.1:create -DprojectGroupId=org.talend.kickoff.qk -DprojectArtifactId=comicbook -DclassName="org.talend.kickoff.qk.comicbook.Application" -Dpath="/comicbook"`

`cd ..`

`mkdir person`

`cd person`

`mvn io.quarkus:quarkus-maven-plugin:0.21.1:create -DprojectGroupId=org.talend.kickoff.qk -DprojectArtifactId=person -DclassName="org.talend.kickoff.qk.person.Application" -Dpath="/person"`

`cd ..`



