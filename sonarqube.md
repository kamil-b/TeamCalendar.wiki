1. Unzip - let's say in "C:\sonarqube" or "/etc/sonarqube", the SonarQube distribution once it's downloaded. (Download Page)

`https://www.sonarqube.org/`

2. Start the SonarQube server:

On Windows, execute:
`C:\sonarqube\bin\windows-x86-xx\StartSonar.bat`

3. To run sonar qube server run this script in git repo of project: 

`mvn sonar:sonar -Dsonar.host.url=http://localhost:9000`
