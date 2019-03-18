It is easy to manage transactions in Sharpbullet. Simply put your code in one of the `Join` or `NewTransaction` methods.

Ninety-nine percent we use the `Join` method. `NewTransaction` method is for special cases to make a database manipulation and commit it regardless of the ongoing transaction. 

Lets see an example:
```c#
            Transaction.Instance.Join(() =>
            {
                do some database operation...
                do another operation...
                a_method_call()
                if(you_think_something_is_not_valid)
                      throw new Exception("....");
            });
```
The code in the example, executed in a transaction. The transaction begins and commits automatically. The transaction rollbacks if an exception is thrown.
