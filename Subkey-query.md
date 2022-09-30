# Build mock
```c#
RegQuery<Computer> regt_computer = new RegQuery<Computer>()
                    .useSetting(x =>
                    {
                        x.Hive = RegistryHive.CurrentConfig;
                        x.SubKey = @"LikeDB_SubKey\Computers";
                        x.View = RegistryView.Registry64;
                    });
                var computers = Enumerable.Range(1, 10).Select(x => new Computer()
                {
                    Name = $"Computer_{x}",
                    Ram = new Ram()
                    {
                        Manufacturer = $"Ram{x}",
                        Size = (int)Math.Pow(x,2)
                    },
                    NetworkCard = new NetworkCard()
                    {
                        Manufacturer = $"NetworkCard{x}",
                        Address = new Address1()
                        {
                            IP = $"127.0.0.{x}",
                            Port = x+80
                        }
                    },
                    Size = new Size() {Width=x+1, Height=x+2 }
                });                    .useSetting(x =>
                    {
                        x.Hive = RegistryHive.CurrentConfig;
                        x.SubKey = @"LikeDB_SubKey\Computers";
                        x.View = RegistryView.Registry64;
                    });
                var computers = Enumerable.Range(1, 10).Select(x => new Computer()
                {
                    Name = $"Computer_{x}",
                    Ram = new Ram()
                    {
                        Manufacturer = $"Ram{x}",
                        Size = (int)Math.Pow(x,2)
                    },
                    NetworkCard = new NetworkCard()
                    {
                        Manufacturer = $"NetworkCard{x}",
                        Address = new Address1()
                        {
                            IP = $"127.0.0.{x}",
                            Port = x+80
                        }
                    },
                    Size = new Size() {Width=x+1, Height=x+2 }
                });
                regt_computer.RemoveAll();
                regt_computer.Insert(computers);
                regt_computer.RemoveAll();
                regt_computer.Insert(computers);
```