# Blueprint41
An Object Graph Mapper for CSharp and Neo4j. 

It has support for defining the object model as a schema. 
It supports refactor scripts written in CSharp, which you can add to your project. 
When you run your program with an older version of the graph, the upgrade script will automatically be executed against the graph. 
It also supports the generation of type-safe data objects, so you know at compile time if your code is compatible with the latest upgrades.

### Getting the Library
Blueprint41 ships as a [NuGet package](https://www.nuget.org/packages/Blueprint41/).	
	
To install it, run `Install-Package Blueprint41` (you can supply a specific version number also if you do not want to automatically use the latest version) in the NuGet Package Manager Console.

[Get started](https://github.com/xirqlz/blueprint41/wiki/Getting-Started) with Blueprint41.