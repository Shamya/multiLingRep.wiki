
    git clone https://github.com/danielsamfdo/springJavaOmegaWiki
    nohup wget  http://www.omegawiki.org/downloads/omegawiki-latest.sql.gz  </dev/null &
    gzip -d omegawiki-latest.sql.gz
    nohup wget http://mirror.cc.columbia.edu/pub/software/apache/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz </dev/null &
    tar xzvf apache-maven-3.3.9-bin.tar.gz

    # TO FIND JAVA HOME : You need to set JAVA_HOME for mvn : http://stackoverflow.com/questions/16931327/where-is-the-java-sdk-folder-in-my-computer-ubuntu-12-04

    vi ~/.bash_profile

    Add the following line
    export PATH=$PATH:/home/dthiyagu/apache-maven-3.3.9/bin
    export PATH
    JAVA_HOME="/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.121-0.b13.el7_3.x86_64/jre"
    export JAVA_HOME
    Exit the file

    source ~/.bash_profile

    mvn -v
    You Should see something similar to this : 
    Apache Maven 3.3.9 (bb52d8502b132ec0a5a3f4c09453c07478323dc5; 2015-11-10T11:41:47-05:00)
    Maven home: /home/dthiyagu/apache-maven-3.3.9
    Java version: 1.8.0_121, vendor: Oracle Corporation
    Java home: /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.121-0.b13.el7_3.x86_64/jre
    Default locale: en_US, platform encoding: UTF-8
    OS name: "linux", version: "3.10.0-514.6.1.el7.x86_64", arch: "amd64", family: "unix"

    cd ~
