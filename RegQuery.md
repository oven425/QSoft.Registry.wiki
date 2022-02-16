# Tiny Database
if you want to have tiny database, registrykey maybe is choice
build comapny has many apps example

## build mock
1. build company data

| Key | Name1|Address
|:---:|:--------------:|:------------------:|
1|One|Address_one
2|Two|Address_two
3|Three|Address_three
4|Four|Address_four
```c#
public class Company
{
    [RegSubKeyName]
    public int Key { set; get; }
    [RegPropertyName(Name = "Name1")]
    public string Name { set; get; }
    public string Address { set; get; }
}
RegQuery<Company> regt_company = new RegQuery<Company>()
            .useSetting(x =>
            {
                x.Hive = RegistryHive.CurrentConfig;
                x.SubKey = @"UnitTest\Company";
                x.View = RegistryView.Registry64;
            });
regt_company.Insert(new List<Company>()
     {
         new Company(){ Key=1, Name = "One" ,Address="Address_one"},
         new Company(){ Key=2, Name = "two" ,Address="Address_two"},
         new Company(){ Key=3, Name = "three" ,Address="Address_three"},
         new Company(){ Key=4, Name = "Four" ,Address="Address_four"},
     });
```
2. build app data

| ID | Name|Version
|:---:|:--------------:|:------------------:|
1|Camera|1.1.1.1
2|Motion|2.2.2.2
3|VLC.exe|3.3.3.3
4|Joystick.cpl|4.4.4.4
5|"IPBoroadcast.exe|5.5.5.5
```c#
public class App
{
    public int ID { set; get; }
    [RegPropertyName(Name ="Name")]
    public string DisplayName { set; get; }
    public Version Version { set; get; }
    [RegIgnore]
    public int Size { set; get; }
}
RegQuery<App> regt_apps = new RegQuery<App>()
            .useSetting(x =>
            {
                x.Hive = RegistryHive.CurrentConfig;
                x.SubKey = @"UnitTest\Apps";
            });
regt_apps.Insert(new List<App>()
            {
                new App(){ID=1, DisplayName="Camera", Version=new Version(1,1,1,1), Size=123 },
                new App(){ID=2, DisplayName="Motion", Version=new Version(2,2,2,2), Size=123 },
                new App(){ID=3, DisplayName="VLC.exe", Version=new Version(3,3,3,3), Size=123 },
                new App(){ID=4, DisplayName="Joystick.cpl", Version=new Version(4,4,4,4), Size=123 },
                new App(){ID=5, DisplayName="IPBoroadcast.exe", Version=new Version(5,5,5,5), Size=123 },
            });
```
3. build mapping data

| CompanyID | AppID
|:---:|:--------------:|
1|1
1|2
2|3
2|4
```c#
public class AppMapping
{
    public int CompanyID { set; get; }
    public int AppID { set; get; }
}
RegQuery<AppMapping> regt_appmapping = new RegQuery<AppMapping>()
            .useSetting(x =>
            {
                x.Hive = RegistryHive.CurrentConfig;
                x.SubKey = @"UnitTest\AppMapping";
                x.View = RegistryView.Registry64;
            });
regt_appmapping.Insert(new List<AppMapping>()
            {
                new AppMapping(){AppID=1, CompanyID=1},
                new AppMapping(){AppID=2, CompanyID=1},
                new AppMapping(){AppID=3, CompanyID=2},
                new AppMapping(){AppID=4, CompanyID=2},
            });
```
## Left join


## truncate
RegistryKey no has autoincreate key, so removeall is ok
```c#
regt_appmapping.RemoveAll();
```
