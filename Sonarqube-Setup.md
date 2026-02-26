# SonarCloud project.

Go to https://sonarcloud.io/ sign up with GitHub, and create an organization.

_The repository MUST be public for free tier_

### Data to get from the SonarCloud Project

* Organization key —> visible in your SonarCloud org settings
* Project key —> visible in your project's Information tab (bottom left)
* Token —> go to My Account → Security → Generate Token → name it something like zeroGarage-local

### Update `pom.xml` properties block
```
<sonar.projectKey>${sonar.projectKey}</sonar.projectKey>
<sonar.organization>${sonar.organization}</sonar.organization>
<sonar.host.url>https://sonarcloud.io</sonar.host.url>
```
### Add plugin to `pom.xml`
```
<plugin>
    <groupId>org.sonarsource.scanner.maven</groupId>
    <artifactId>sonar-maven-plugin</artifactId>
    <version>4.0.0.4121</version>
</plugin>
```

### Add maven properties and profiles via `settings.xml`
```
<profiles>
    <profile>
        <id>sonar</id>
        <properties>
            <sonar.projectKey>your_real_project_key</sonar.projectKey>
            <sonar.organization>your_real_org_key</sonar.organization>
            <sonar.token>your_real_token</sonar.token>
        </properties>
    </profile>
</profiles>

<activeProfiles>
    <activeProfile>zeroGarage</activeProfile>
    <activeProfile>sonar</activeProfile>
</activeProfiles>
```

_Then add settings.xml file to `.gitignore`_
___

### Configure IntelliJ

* Go to File → Settings → Build, Execution, Deployment → Build Tools → Maven
* Set "User settings file" to your .mvn/settings.xml path
* Check "Override"
* Click Apply

### Install the SonarLint plugin:

* Go to File → Settings → Plugins
* Search for SonarQube
* Install it and restart IntelliJ
* After restart go to File → Settings → Tools → SonarQube
* Click "Add connection" → SonarCloud
* Paste your token
* Select your organization and bind it to the project
___

### Test manually

Run `mvn clean verify sonar:sonar`

If the terminal returns something like:
```
ANALYSIS SUCCESSFUL, you can find the results at:
https://sonarcloud.io/dashboard?id=YOUR_PROJECT_KEY
```
___

## Create the pre-push hook

Create a file at `.git/hooks/pre-push`

```
#!/bin/sh

echo "🔍 Running SonarCloud analysis before push..."

mvn clean verify sonar:sonar

STATUS=$?

if [ $STATUS -ne 0 ]; then
  echo "❌ SonarQube analysis failed. Push blocked."
  exit 1
fi

echo "✅ SonarCloud passed. Proceeding with push."
exit 0
```
Make it executable:
* ```chmod +x .git/hooks/pre-push```
___

### Test the hook
Make a small change to a file.

```
git add .
git commit -m "test: sonarcloud hook"
git push
```
You should see the analysis running in your terminal before the push completes. If the quality gate passes, the push goes through. If not, it gets blocked and you'll see the failure reason.