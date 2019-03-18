Base class `SbEntity` comes preconfigured with optimistic locking. There is a field called `RowVersion` for this.

When an entity is read from the database, the `RowVersion` field has the database value at that point.

Then, if we try to update that entity, Sharpbullet compares the Rowversion values both the database and the property. If they match then update is made else a `SbUpdateException` exception is thrown. 

This means between our read and update, this record is updated or deleted. Because every update increments the `Rowversion` value.

> What is this for? Sometimes in an application, more than one user can try to update the same record. This can cause data problems. Optimistic locking prevents this.

```c#
    public class SbUpdateException : Exception
    {
        public Type EntityType { get; set; }
        public int Id { get; set; }
    }
```