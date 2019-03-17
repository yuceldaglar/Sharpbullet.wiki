For an easy start, we can use `SbEntity` class as a base class for our entities. It comes preconfigured with two most basic fields, one for primary key and one is for optimistic locking.
```c#
        public Int32 Id
        public byte RowVersion
```
If you wish you can make your own base class from scratch. You can look at `SbEntity` to see how it is done:
```c#
    [FieldDefinition(TypeName = "Int32", IsFiltered = false)] //For primary key 
    [EntityDefinition(IdMethod = IdMethod.Identity, OptimisticLockField="RowVersion")]
    public class SbEntity
    {...
```
## Entity Properties
An ORM is like teleportation between two worlds, SQL and .net. In the .net world, we don't care how much space a string takes in memory. But in databases, size is an important aspect of data types. This applies to string, decimal and byte array properties. But like much of the things, this kind of issue comes preconfigured with Sharpbullet. Lets look at the default mappings between .net and sql types:

| .Net | Sql |
| --- | --- |
| Byte | tinyint |
| String | nvarchar(100) |
| Int32 | int |
| Int64 | bigint |
| Boolean | bit |
| Decimal | decimal(18,4) |
| Double | real |
| DateTime | DateTime |
| Text | ntext |
| Byte[] | varbinary(100) |

## How to Change Length, Scale or Precision
You can see above that default Length is 100, default precision is 18 and default scale is 4. These are optimal values according to my experiences. They can be easily changed with and attribute on property. Lets see how:
```c#
     [FieldDefinition(Length = 200)]
     public string Connection { get; set; }

     [FieldDefinition(Precision = 18, Scale = 2)]
     public decimal Price{ get; set; }
```