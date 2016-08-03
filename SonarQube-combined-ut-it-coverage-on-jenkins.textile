Requirement：
1、Jenkins、SonarQube Installed
2、SonarQube jenkins plugin installed

Do：
1、 add build step "Execute SonarQube Scanner"
2、set "Analysis properties" below this
<pre><code>sonar.projectKey=YYL::ALL
sonar.projectName=YYL::ALL
sonar.projectVersion=1.0
sonar.sources=.
sonar.sources=src/main/java
sonar.java.binaries=target/classes
sonar.jacoco.reportPath=target/coverage-reports/jacoco-ut.exec
sonar.jacoco.itReportPath=target/coverage-reports/jacoco-it.exec
</code></pre>
if u want know what the Parameters mean, pls see [Analysis+Parameters](http://docs.sonarqube.org/display/SONAR/Analysis+Parameters "Analysis+Parameters").