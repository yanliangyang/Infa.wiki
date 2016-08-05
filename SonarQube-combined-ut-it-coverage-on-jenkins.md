Requirement：
1、Jenkins、SonarQube Installed
2、SonarQube jenkins plugin installed

Do：
1、 add build step "Execute SonarQube Scanner"
[![add excute sonarqube scanner](jenkins job "add excute sonarqube scanner")](https://github.com/yanliangyang/Infa/blob/master/image/2016-08-03_151326.png "add excute sonarqube scanner")
2、set "Analysis properties" below this
<pre><code>sonar.projectKey=YYL::ALL
sonar.projectName=YYL::ALL
sonar.projectVersion=1.0
sonar.sources=.
sonar.java.binaries=target/classes
sonar.jacoco.reportPath=target/coverage-reports/jacoco-ut.exec
sonar.jacoco.itReportPath=target/coverage-reports/jacoco-it.exec
</code></pre>
if u want know what the Parameters mean, pls see [Analysis+Parameters](http://docs.sonarqube.org/display/SONAR/Analysis+Parameters "Analysis+Parameters").

Result:
1、It will show the UT and IT Coverage Report on Sonarqube
[![sonarqube show ut and it coverage report](sonarqube result "sonarqube show ut and it coverage report")](https://github.com/yanliangyang/Infa/blob/master/image/2016-08-05_155733.png "sonarqube show ut and it coverage report")