Creating Code Coverage Reports for Unit Tests With the JaCoCo Maven Plugin

1. Add this in pom file.
* if u have same node in your xml file,merge it.
* if u have pom files in different folder,child pom will inherit parent pom.
* if child pom have same node, merge it in parent pom and delete it in child pom.

```
<build>
	<plugins>
		<plugin>
			<groupId>org.jacoco</groupId>
			<artifactId>jacoco-maven-plugin</artifactId>
			<version>0.7.7.201606060606</version>
			<executions>
				<!--
					Prepares the property pointing to the JaCoCo runtime agent which
					is passed as VM argument when Maven the Surefire plugin is executed.
				-->
				<execution>
					<id>pre-unit-test</id>
					<goals>
						<goal>prepare-agent</goal>
					</goals>
					<configuration>
						<!-- Sets the path to the file which contains the execution data. -->
						<destFile>${project.build.directory}/coverage-reports/jacoco-ut.exec</destFile>
						<!--
							Sets the name of the property containing the settings
							for JaCoCo runtime agent.
						-->
						<propertyName>surefireArgLine</propertyName>
					</configuration>
				</execution>
				<!--
					Ensures that the code coverage report for unit tests is created after
					unit tests have been run.
				-->
				<execution>
					<id>post-unit-test</id>
					<phase>test</phase>
					<goals>
						<goal>report</goal>
					</goals>
					<configuration>
						<!-- Sets the path to the file which contains the execution data. -->
						<dataFile>${project.build.directory}/coverage-reports/jacoco-ut.exec</dataFile>
						<!-- Sets the output directory for the code coverage report. -->
						<outputDirectory>${project.reporting.outputDirectory}/jacoco-ut</outputDirectory>
					</configuration>
				</execution>
			</executions>
		</plugin>
		<plugin>
			<groupId>org.apache.maven.plugins</groupId>
			<artifactId>maven-surefire-plugin</artifactId>
			<version>2.15</version>
			<configuration>
				<!-- Sets the VM argument line used when unit tests are run. -->
				<argLine>${surefireArgLine}</argLine>
				<!-- Skips unit tests if the value of skip.unit.tests property is true -->
				<skipTests>${skip.unit.tests}</skipTests>
			</configuration>
		</plugin>
	</plugins>
</build>
```

2. The command ```mvn clean test``` runs unit tests and creates the code coverage report for unit tests to the directory target/site/jacoco-ut