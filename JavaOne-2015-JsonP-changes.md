#  What's new in Java API for JSON processing (JSR 374) CON 3561

## IETF RFC 7159 (New JSON Standard) 
* Changes
** Any JSON value can be the root of a JSON
** Originally (RFC 4627) the root must be a JSON array or object

Json API changes
* Json class
** public static JSonString createValue(String value)
** public static JSonNumber createValue(int value)
* JsonReader
** defualt JsonValue readValue()
* JsonWriter
** default void write JsonValue()


## JsonArray and JsonObject transformations
* Transformation onimmutable JsonArray and JsonObject
* Low level operations used in JsonPatch
* Use builder patter (JsonBuilder)
** Create builder with initial JsonArray or JsonObject
** Add editing operations to builders
** Builder returns immutable JsonArray or JsonObject when done.

JsonArray target = Json.createArrayBuilder().add().build();
JsonArrayBuilder builder = Json.create

(zie foto)


## JSON Pointer

* Specification: IETF RFC 6901
* String syntax for identifying a specific value
** /authoer/name
** /parents/0
* Escaping of special characters
** '/' => '~1'
** '~' => '~0'
* Is always absolute, relative is *not* allowed.


    JsonStructure commit = reader.read();
    JsonPointer p = new JsonPointer("/author/name");
    JsonValue name = p.getValue(commit);

* Apply operations to a pointer
** add(JsonStructure, JsonValue)
** replace(JsonStructure, JsonValue)
** remove(JsonStructure)


    JsonStructure commit = reader.read();
    JsonPointer p = new JsonPointer("/author/name");
    JsonStructure newCommit = p.replace(commit, Json.createValue("andugumbrecht"));



## JSON Patch, JSON merge patch

* How are you updating JSON documents?
* PUT? Not always intention clear 
** if you put a null in a field, is it deleted, or nullified
** how to represent move a substructure within a document??
* Json patch -==> solution

* Standardise update operation
* sequence of operations (insert, update, delete)

(foto's)


* Extra operation, not mandated by the spec:
** Diff between two documents 
   This is useful in case of conflicts (allows Reverse operation)


JsonArray diff = JsonPatch.diff(commit1, commit2);


### Json merge patch
* Standardised *update* operation
* Passing null value means delete
* Hence you cannot nullify something
* Again: extra operation, not mandated by the spec ==> Diff between two documents 

## JSON Queries
* Working with java.util.stream.Stream
* A JsonObject is a Map, and a JsonArray is a list, so queries cna be implemented using streams and lambda's
* Get concurrent processing for free
* we need collectors that return JsonArray or JsonObject instead of List or Map

### New static methods:
* JSonCollectors.toJsonArray()
** Accumulates values in a JsonArray



    JsonArray contacts = ....
    
    JsonArray result = contacts.getValuesAs(JsonObject.class).stream()
        .filter(x -> "F").equals(x.getString("gender")))
        .map(x -> x.get("name"))
        .collect(JsonCollectors.toJsonArray());


    JsonArray result2 = contacts.getValuesAs(JsonObject.class).stream()
        .filter(x -> "F").equals(x.getString("gender")))
        .collect(JsonCollectors.toJsonObject());

    JsonArray result3 = contacts.getValuesAs(JsonObject.class).stream()
        .collect(JsonCollectors.groupingBy(
           x -> ((JsonObject)x).getString("gender")));


    index = -1;
    JsonPatchBuilder builder = new JsonPatchBuilder();
    contacts.getValuesAs(JsonObject.class).stream()
        .peek(p -> index==)
        .filter(p  -> p.containsKey("age"))
        .forEach(p -> builder.replace("/"+index+"/age", p.getInt("age") + 1 ));
        
    JsonArray patch = builder.build();
        
    JsonArray result = (new JsonPatch(patch)).apply(contacts);


* toJsonObject()
** Accumulates 
* groupBy()
** implements a "group by" operations on the values.

## Big JSON Processing

Use cases: 
* JSON contents is too big to build data model in memory
* Dynamically generated JSON
* Usually interested in only small fraction of data

New JsonParser API
* JsonParser parses JSON using streaming model
* pull model, under user control
* efficient in execution and memory usage
* low level, token based
