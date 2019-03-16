# Getting Started

## How to initialize library
To initialize Sharpbullet, minimum requirement is to initialize database connection information.
```c#
Transaction.SetConnection(dbType, connection);
```

An optional step is to run auto migration.

```c#
SharpBullet.OAL.Schema.SchemaHelper.Migrate(
             baseType,     // base class of all entities
             true,         // if true, runs all migrations otherwise generates and returns migration sql
             Transaction.Instance, // the database configured with SetConnection
             anAssembly); // this is the assembly which contains entity classes
```

Migrate function finds all classes in the `anAssembly` derived from 'baseType'.

A more concrete example, from unit test project:
```c#
SharpBullet.OAL.Schema.SchemaHelper.Migrate(
                typeof(SbEntity), true, Transaction.Instance, this.GetType().Assembly);
```