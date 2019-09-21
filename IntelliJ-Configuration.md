This page describe the initial configuration of IntelliJ IDEA that will be used for developing the solution.

# Pre-Installed Software
- Notepad++ - https://notepad-plus-plus.org/download/v7.7.1.html
- Git for Windows - https://git-scm.com/download/win
- Java 11 - https://www.oracle.com/technetwork/java/javase/downloads/jdk11-downloads-5066655.html

# Setup environment variables
The following environment variables need to be configured:
- JAVA_HOME: pointing to the Java JDK installation folder. It is important to not use spaces in the path, use: `C:\PROGRA~1\Java\jdk-11.0.4`

Add `%JAVA_HOME%\bin` into Path environment variable.

# Proxy Settings
1. Open IntelliJ IDEA, go to **File** then **Settings**.
2. Select **HTTP Proxy** under **System Settings**.
3. Click **Manual proxy configuration** and select the **HTTP** option.
4. Fill in `zactn13003p1.vodacom.corp` as the **Host name** and `8080` as the **Port number**
5. Click the **OK** button.

## Proxy Certificates
**THIS IS A COMPLETE AND UTTER DISASTER -- CAN'T GET IT WORKING AT ALL -- thanks proxy**
When a Scala SDK is downloaded through the IDE it will fail with errors shown in `C:\Users\fouldsjo\.sbt\boot`. This is because I am behind a corporate firewall and need to add the company root certificate.

```shell
PS C:\> cd C:\PROGRA~1\Java\jdk-11.0.4\lib\security\
PS C:\Program Files\Java\jdk-11.0.4\lib\security> cp C:\tmp\*.cer .
PS C:\Program Files\Java\jdk-11.0.4\lib\security> keytool -keystore cacerts -importcert -alias vodacomRoot -file root.cer
PS C:\Program Files\Java\jdk-11.0.4\lib\security> keytool -keystore cacerts -importcert -alias vodacomSub -file sub.cer
PS C:\Program Files\Java\jdk-11.0.4\lib\security> keytool -keystore cacerts -importcert -alias vodacomProxy -file proxy.cer
```

The default password is `changeit`. Repeat these steps for the the other JRE and JDK and the jbr folders.

```shell
PS C:\> cd "C:\Program Files\JetBrains\IntelliJ IDEA Community Edition 2019.2.2\jbr"
PS C:\Program Files\JetBrains\IntelliJ IDEA Community Edition 2019.2.2\jbr> cp C:\tmp\*.cer .
PS C:\Program Files\JetBrains\IntelliJ IDEA Community Edition 2019.2.2\jbr> keytool -import -alias ca -file root.cer -keystore cacerts -storepass changeit
```


# Scala Plugin
1. Open IntelliJ IDEA, go to **File** then **Settings**.
2. Select **Plugins**.
3. Click the **Install** button next to the **Scala** plugin.
4. Click the **Restart IDE** button.

# Create a Project
1. Open IntelliJ IDEA, go to **File**, **New** and then **Project...**.
2. Select **Maven** as the project type.
3. Click the **New...** button next to the **Project SDK** and select `C:\Program Files\Java\jdk1.8.0_221`.
4. Click **Next**, enter `com.foulds` as the **GroupID** and `iislogs` as the **ArtifactID** and click **Next**.
5. On the following screen enter the **Project name** and select the **Project location** and click the **Finish** button.

# Web References
- scala sbt and corporate proxy - https://stackoverflow.com/questions/41981320/scala-sbt-and-corporate-proxy-suncertpathbuilderexception
- Extracting the CA Certificate using OpenSSL - https://documentation.commvault.com/commvault/v11/article?p=7843.htm
- sameersbn/squid - https://hub.docker.com/r/sameersbn/squid/
- https://hub.docker.com/r/datadog/squid
- https://stackoverflow.com/questions/13803459/how-to-use-sbt-from-behind-proxy
- https://intellij-support.jetbrains.com/hc/en-us/community/posts/115000094584-IDEA-Ultimate-2016-3-4-throwing-unable-to-find-valid-certification-path-to-requested-target-when-trying-to-refresh-gradle?page=1#community_comment_115000405564