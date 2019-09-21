How I create this project backend with micronaut.

# Needed
* JDK 8
* Apache Maven 3.6
* GraalVM 19.1

# Install Micronaut

I install micronaut with SDKMAN: `sdk install micronaut 1.2.0`

# Create project

I create the Micronaut project (only maven modules that are microservice, not non microservice modules)

`mn create-federation -b=maven -l=java -s=org.talend.kickoff.mn.api.api,org.talend.kickoff.mn.person.person,org.talend.kickoff.mn.comicbook.comicbook -x backend`

I add a common module with Intellij.


