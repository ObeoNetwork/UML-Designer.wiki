_Before all, you must get this repository and open your terminal at the repository root level with maven and Java available in your path._

# Update-sites / Products

In UML Designer, we use target-platforms to define explicitly plugins and features available in the build context. We use it also to work on UML Designer in our Eclipse IDE.
> To use it, you may import the releng/org.obeonetwork.dsl.uml2.target project in your own IDE and set the ".target" as target-platform.

**[SysML Designer](https://github.com/ObeoNetwork/SysML-Designer)** extends **UML Designer** and deals with systems engineering applications.
UML Designer and SysML Designer are both provided in the **UML Designer Product**.

The schema below explains dependencies:

![Build dependencies](https://github.com/ObeoNetwork/UML-Modeling/blob/sirius/plugins/org.obeonetwork.dsl.uml2.design.doc/doc/images/UMLDesignerDependencies.png?raw=true)

## **Build the UML Designer update-site**

If you have Java and Maven, you can build UML Designer in one command line:

`mvn clean package`

> You will retrieve the update site in: **packaging/org.obeonetwork.dsl.uml2.update/target/repository**

To do the same thing but with tests:

`mvn clean verify`

This command build:

![Build plugins](https://github.com/ObeoNetwork/UML-Modeling/blob/sirius/plugins/org.obeonetwork.dsl.uml2.design.doc/doc/images/UMLDesignerBuildPlugins.png?raw=true)

## **Build a product**

We have a dedicated command for the product because it requires [SysML Designer](https://github.com/ObeoNetwork/SysML-Designer) that we could want to rebuild.

`mvn clean package 
-f releng/org.obeonetwork.dsl.uml2.product.parent/pom.xml`

> You will retrieve product in: **packaging/org.obeonetwork.dsl.uml2.product/target/products/**

This command build:

![Build product](https://github.com/ObeoNetwork/UML-Modeling/blob/sirius/plugins/org.obeonetwork.dsl.uml2.design.doc/doc/images/UMLDesignerBuildProduct.png?raw=true)

>We can specify the previous UML Designer update-site:
>
>`... -Duml-site=file:./packaging/org.obeonetwork.dsl.uml2.update/target/repository`
>
>With the same logic, we can specify a custom Sysml Designer:
>
>`... -Dsysml-site=file:../SysML-Designer/packaging/org.obeonetwork.dsl.sysml.update/target/repository`