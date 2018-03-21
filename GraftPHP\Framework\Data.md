Convenient container for manipulating the output of database select queries, or any other non-persistent data storage needs.

```
$foo = new Data();
```

## Methods

### append(mixed $item)
Appends `$item` to the end of the collection.
```
$foo->append(['name' => 'value']);
$foo->append($variable);
```

### count()
Returns the number of items in the collection.
```
echo $foo->count();
```

### first()
Returns the first item of the collection
```
$first_item = $foo->first();
```

### populate(object $object)
Fill a collection with the provided object
```
$foo = Data::populate($database_query_result_object);
```