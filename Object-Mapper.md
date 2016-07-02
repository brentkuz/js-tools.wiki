## Object Mapper

Object Mapper is a module I created to map object-to-object based on a predefined mapping function. It is essentially a singleton that is created and configured at run-time and stores key-value mappings.

**Example:**
Let's say I have the following two objects:

     var someObj = { prop1: 'asdf', prop2: 123 };  
     var anotherObj = { prop1: '', prop2: '', aMethod: function(){ alert(this.prop1); } };

We can pretend that someObj is JSON returned by an API and anotherObj is a domain object in out client app. Obviously, I could manually map between these objects like so:

    anotherObj.prop1 = someObj.prop1;
    anotherObj.prop2 = someObj.prop2;

but this tends to be a burden with more complex objects. With Object Mapper, I can create mappings at run-time and use them as needed:

     my.objectMapper.createMap('obj1->obj2', function(from, to){
        to.prop1 = from.prop1;
        to.prop2 = from.prop2;
     };
 
Then anytime I need to map between these two types, I can do this:

    my.objectMapper.map('obj1->obj2', someObj, anotherObj);