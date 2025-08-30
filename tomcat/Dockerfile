from 	openjdk:11 as build_artifact
run	apt update && apt install maven -y
run	git clone -b docker https://github.com/devopshydclub/vprofile-project.git
run 	cd vprofile-project && mvn install

from	tomcat:8-jre11
run	rm -rf /usr/local/tomcat/webapps/*
copy	--from=build_artifact vprofile-project/target/vprofile-v2.war /usr/local/tomcat/webapps/ROOT.war
expose	8080
cmd	["catalina.sh","run"]
