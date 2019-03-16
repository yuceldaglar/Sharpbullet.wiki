Sharpbullet prefers auto migration as migration strategy. It is a one line of code, you can see at [[Getting-Started]] page.

Auto migration does:
* create new tables for newly added entities,
* adds columns for newly added properties to entities,
* changes size or type for entity properties,
* creates indexes for entity properties,

Sharpbullet does not automatically drop fields or tables, because it is irreversible. But it can generate drop statements. These scripts can be used manually.