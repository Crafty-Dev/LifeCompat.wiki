## LifeCompat Documentation

LifeCompat currently offers 3 APIs.
- [An Event API](https://github.com/Crafty-Dev/LifeCompat/wiki/Event-API)
- [A Bucket API](https://github.com/Crafty-Dev/LifeCompat/wiki/Bucket-API)
- [An Energy API](https://github.com/Crafty-Dev/LifeCompat/wiki/Energy-API)

**The Event API** comes with a set of basic events (block breaks, block changes, item uses, etc...). This allows you to hook into the most common game mechanics without the need of creating your own Events.
The event list is continually updated.

**The Bucket API** provides an easy way to add custom buckets to the game by managing all essential game hooks. You can decide to either create a whole new bucket group or add your bucket to an existing bucket group (like minecraft's "iron" group).

**The Energy API** allows you to create blocks that use, provide or contain energy. To make your life as easy as possible there are plenty of built-in classes that help you implementing the energy logic for your blocks in nearly no time.