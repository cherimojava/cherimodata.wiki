To install a new customized mongoDB mvn artefact after creating and installing it with gradle (`gradlew jar install`) run:

`mvn org.apache.maven.plugins:maven-install-plugin:2.3.1:install-file -Dfile='/Users/pknobel/.m2/repository/org/mongodb/mongo-java-driver-core/3.0.0-cj/mongo-java-driver-core-3.0.0-cj.jar' -DgroupId=org.mongodb -DartifactId=mongo-java-driver-core -Dversion=3.0.0-cj -Dpackaging=jar -DlocalRepositoryPath='/Users/pknobel/ws/oss/cherimodata/tmplib'`

`mvn org.apache.maven.plugins:maven-install-plugin:2.3.1:install-file -Dfile='/Users/pknobel/.m2/repository/org/mongodb/bson/3.0.0-cj/bson-3.0.0-cj.jar' -DgroupId=org.mongodb -DartifactId=bson -Dversion=3.0.0-cj -Dpackaging=jar -DlocalRepositoryPath='/Users/pknobel/ws/oss/cherimodata/tmplib'`

`mvn org.apache.maven.plugins:maven-install-plugin:2.3.1:install-file -Dfile='/Users/pknobel/.m2/repository/org/mongodb/mongo-java-driver/3.0.0-cj/mongo-java-driver-3.0.0-cj.jar' -DgroupId=org.mongodb -DartifactId=mongo-java-driver -Dversion=3.0.0-cj -Dpackaging=jar -DlocalRepositoryPath='/Users/pknobel/ws/oss/cherimodata/tmplib'`