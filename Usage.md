## Basic usage

Using LibSass-net is fairly easy and the most basic setup is composed of 2 steps

1) Installation
Simply execute this command in your package management console: 
```
Install-Package libsassnet.Web
```
the instalation will take care of adding `.scss` http handler to you `Web.config`


2) Adding a bundle
```csharp
 bundles.Add(new SassBundle("~/Content/css").Include(
           "~/sass/site.scss"));
```


## Advanced usage

1) Installation
Simply execute this command in your package management console: 
```
Install-Package libsassnet
```

#### Compiling a file

```csharp
var sassCompiler = new SassCompiler();

var compact = sassCompiler.CompileFile(@"C:\<path to scss file>\Site.scss", OutputStyle.Compact);

System.IO.File.WriteAllText(@"C:\compact.css", compact.CSS);
``` 

#### Compiling a string

```csharp
var sassCompiler = new SassCompiler();

var result =  sassCompiler.Compile("body { color:blue; }");

System.IO.File.WriteAllText(@"C:\compact.css", result);
``` 


#### Available output styles

* OutputStyle.Nested
* OutputStyle.Expanded
* OutputStyle.Compact
* OutputStyle.Compressed
* OutputStyle.Echo