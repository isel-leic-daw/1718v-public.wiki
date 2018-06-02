To host the MITREId Connect OIDC Provider server on GCP, perform the following steps:

* Provision a CentOS VM on GCP.
* On the instance, run `sudo yum -y update`.
* On the instance, run `sudo yum -y install tomcat`.
  * This will install the [Tomcat](http://tomcat.apache.org) server on the VM. This server is required to host the WAR (Web Archive) produced by the MITREId build process. For Spring Boot we don't need this because the server is already embedded into the JAR.
* On the instance, run `sudo systemctl start tomcat` and `sudo systemctl enable tomcat`.
* On the MITREId source code, edit the `src/main/webapp/WEB-INF/server-config.xml` file. Replace the hostname in the `issue` property with the *IP of the GCP instance* and remove the port, so the standard port is used (example:   `<property name="issuer" value="http://35.230.141.228/openid-connect-server-webapp/" />`).