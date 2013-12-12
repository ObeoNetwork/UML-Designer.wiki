_Before all, you must get this repository and open your terminal at the repository root level with maven and Java available in your path._

# Update-sites / Products

## **Build the UML Designer update-site**

`mvn clean package`

> You will retrieve the update site in packaging/org.obeonetwork.dsl.uml2.update/target/org.obeonetwork.dsl.uml2.update-X.X.X-SNAPSHOT.zip
or packaging/org.obeonetwork.dsl.uml2.update/target/repository

To do the same thing but with tests:

`mvn clean verify`

## **build a product**
We have a dedicated command for the product because it requires [SysML Designer](https://github.com/ObeoNetwork/SysML-Designer) that we could want to rebuild.

`mvn clean package 
-f releng/org.obeonetwork.dsl.uml2.product.parent/pom.xml`

> You will retrieve product in **packaging/org.obeonetwork.dsl.uml2.product/target/products/

>We can specify the previous UML Designer update-site:
>
>`... -Duml-site=file:./packaging/org.obeonetwork.dsl.uml2.update/target/repository`
>
>With the same logic, we can specify a custom Sysml Designer:
>
>`... -Dsysml-site=file:../SysML-Designer/packaging/org.obeonetwork.dsl.sysml.update/target/repository`