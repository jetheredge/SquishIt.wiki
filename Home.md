For a basic tutorial, please go "here":http://www.codethinked.com/post/2010/05/26/SquishIt-The-Friendly-ASPNET-JavaScript-and-CSS-Squisher.aspx

[[Using SquishIt programmatically without the file system]]

## Quick Reference

### Embedded Resources

The format for the resource path is __«assemblyName»://«resourceNameFromPath»__. The name of the assembly must match the default namespace for the assembly, until [this bug](https://github.com/jetheredge/SquishIt/issues/121) is resolved.

Example of Adding EmbeddedResource to Bundle:

```
Bundle.JavaScript()
    .AddEmbeddedResource("~/Content/my.js", "Web.Site.Assembly.Name://Content.my.js")
```