_Before all, you must get this repository and open your terminal at the repository root level with maven and Java available in your path._

# Update-sites / Products
![Build dependencies](https://github.com/ObeoNetwork/UML-Modeling/blob/sirius/plugins/org.obeonetwork.dsl.uml2.design.doc/doc/images/UMLDesignerDependencies.png?raw=true)
In UML designer, we use target-platforms to define explicitly plugins and features available in the build context.

## **Build the UML Designer update-site**
![Build plugins](https://github.com/ObeoNetwork/UML-Modeling/blob/sirius/plugins/org.obeonetwork.dsl.uml2.design.doc/doc/images/UMLDesignerBuildPlugins.png?raw=true)

`mvn clean package`

> You will retrieve the update site in: **packaging/org.obeonetwork.dsl.uml2.update/target/repository**

To do the same thing but with tests:

`mvn clean verify`

## **Build a product**
![Build product](https://github.com/ObeoNetwork/UML-Modeling/blob/sirius/plugins/org.obeonetwork.dsl.uml2.design.doc/doc/images/UMLDesignerBuildProduct.png?raw=true)
We have a dedicated command for the product because it requires [SysML Designer](https://github.com/ObeoNetwork/SysML-Designer) that we could want to rebuild.

`mvn clean package 
-f releng/org.obeonetwork.dsl.uml2.product.parent/pom.xml`

> You will retrieve product in: **packaging/org.obeonetwork.dsl.uml2.product/target/products/**

>We can specify the previous UML Designer update-site:
>
>`... -Duml-site=file:./packaging/org.obeonetwork.dsl.uml2.update/target/repository`
>
>With the same logic, we can specify a custom Sysml Designer:
>
>`... -Dsysml-site=file:../SysML-Designer/packaging/org.obeonetwork.dsl.sysml.update/target/repository`