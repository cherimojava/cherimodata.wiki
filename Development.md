To install a new customized mongoDB mvn artefact after creating and installing it with gradle (`gradlew jar install`) run:

`mvn org.apache.maven.plugins:maven-install-plugin:2.3.1:install-file -Dfile='/home/pknobel/.m2/repository/org/mongodb/mongodb-driver/3.0.0-cj/mongodb-driver-3.0.0-cj.jar' -DgroupId=org.mongodb -DartifactId=mongodb-driver -Dversion=3.0.0-cj -Dpackaging=jar -DlocalRepositoryPath='/home/pknobel/workspace/cherimodata/tmplib'`

`mvn org.apache.maven.plugins:maven-install-plugin:2.3.1:install-file -Dfile='/home/pknobel/.m2/repository/org/mongodb/bson/3.0.0-cj/bson-3.0.0-cj.jar' -DgroupId=org.mongodb -DartifactId=bson -Dversion=3.0.0-cj -Dpackaging=jar -DlocalRepositoryPath='/home/pknobel/workspace/cherimodata/tmplib'`