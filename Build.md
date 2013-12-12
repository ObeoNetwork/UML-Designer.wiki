_Before all, you must get this repository and open your terminal at the repository root level with maven and Java available in your path._

# Update-sites / Bundles

1. Build an update-site
`mvn clean package`
You will retrieve the update site in packaging/org.obeonetwork.dsl.uml2.update/target/org.obeonetwork.dsl.uml2.update-X.X.X-SNAPSHOT.zip
or packaging/org.obeonetwork.dsl.uml2.update/target/repository

2. Build an update-site and launch tests
`mvn clean verify`

3. build a product
`mvn clean package 
-f releng/org.obeonetwork.dsl.uml2.product.parent/pom.xml
-Duml-site=file:./packaging/org.obeonetwork.dsl.uml2.update/target/repository`