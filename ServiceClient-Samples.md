* FullSample
```csharp
using (var serviceClient = new MasterData1000
                                 .ServiceClient("net.tcp://localhost:10000/MasterData/"))
{
  serviceClient.OnClientEvent += (e) =>
  {
    Console.WriteLine($"event=>{e.ToString()}");
  };
  while (!serviceClient.IsOpened)
  {
    Thread.Sleep(100);
    Console.WriteLine("not Connected");
  }
  if (await serviceClient
             .NewQuery<MasterData1000.Medicine>()
             .Where(m => m.Name.StartsWith("A"))
             .OrderBy(m => m.Identifier)
             .Paging(1, 2)
             .ToListAsync() is var medList && medList.IsOk)
  {
    Console.WriteLine($"Query medicine Data={medList.Data.ToJson()}");
    Console.WriteLine($"sql {medList.Debug}");
    medList.Data.ForEach(m => Console.WriteLine(m.Name));
  }
  else
    Console.WriteLine($"Query medicine Error Result='{medList.Status}' ({medList.StatusAsInt})");
}
```
* Where with item as result
```csharp
if (await serviceClient
    .NewQuery<MasterData1000.Medicine>()
    .Where(m => m.Name.StartsWith("A"))
    .FirstOrDefaultAsync() is var med && med.IsOk)
```

* Where with orderby and item as result 
```csharp
if (await serviceClient
    .NewQuery<MasterData1000.Medicine>()
    .Where(m => m.Name.StartsWith("A"))
    .OrderBy(m => m.Identifier)
    .FirstOrDefaultAsync() is var med && med.IsOk)
```

* Where with List as result 
```csharp
if (await serviceClient
    .NewQuery<MasterData1000.Medicine>()
    .Where(m => m.Name.StartsWith("A"))
    .ToListAsync() is var medList&& medList.IsOk)
```

* Where with orderby and list as result 
```csharp
if (await serviceClient
    .NewQuery<MasterData1000.Medicine>()
    .Where(m => m.Name.StartsWith("A"))
    .OrderBy(m => m.Identifier)
    .ToListAsync() is var medList&& medList.IsOk)
```

* Where with orderby desc and list as result 
```csharp
if (await serviceClient
    .NewQuery<MasterData1000.Medicine>()
    .Where(m => m.Name.StartsWith("A"))
    .OrderByDescending(m => m.Identifier)
    .ToListAsync() is var medList&& medList.IsOk)
```
* Where with orderby, paging and list as result 
```csharp
if (await serviceClient
    .NewQuery<MasterData1000.Medicine>()
    .Where(m => m.Name.StartsWith("A"))
    .OrderBy(m => m.Identifier)
    .Paging(10, 100)
    .ToListAsync() is var medList&& medList.IsOk)
```