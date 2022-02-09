Welcome to the QSoft.Registry wiki!

# Introduction

## Queryable
quick start
```c#
public InsalledApp
{
    public string Name{set;get;}
    
}
var regt_install = new RegQuery<InsalledApp>();

var where = regt_install.Where(x=>x.DisplayName!="");
```
[https://github.com/oven425/QSoft.Registry/wiki/Queryable](more information)