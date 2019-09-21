h1. How I create this project backend with micronaut.

# Step 0 : Needed
* [SDKMan](https://sdkman.io/) 
* Use SDKMan to install a JDK 8 (`sdk install java 8.0.222-zulu), or use your own JDK 8.
* Use SDKMan to install a Apache Maven 3.6 ( `sdk install maven 3.6.2`) , or use your own Maven 3.6.
* Use SDKMan to install GraalVM 19.1 (`sdk install java 19.2.0-grl`)

# Step 1 : Install Micronaut

I install micronaut with SDKMAN: `sdk install micronaut 1.2.0`

# Step 2 : Create project

I create the Micronaut project (only maven modules that are microservice, not non microservice modules), on an empty directory.

`mn create-federation -b=maven -l=java -s=org.talend.kickoff.mn.api.api,org.talend.kickoff.mn.person.person,org.talend.kickoff.mn.comicbook.comicbook -x backend`

I add a common module with Intellij.


