The database communication class, implements a fluent interface and works with MySQL compatible database servers. A connection to the database server is established with the class is instantiated, using the credentials entered in the config file.

```
$foo = new DB();
```

## Methods

### columnExists($tablename, $column)
Returns true if the given `$column` exists within `$table`.
```
if ($foo->columnExists('mytable', 'mycolumn')) {
    echo "Column exists!";
}
```

### createTable($tablename, $idcolumn)
Creates a new table in the database schema, `$idcolumn` is set as a `INT` field with the `AUTO_INCREMENT` and `PRIMARY KEY` options.
```
$foo->createTable('mytable', 'myprimarykey');
```

### delete()
Execute a delete statement based on the current object properties.
```
$foo->table('mytable')
    ->where('mycolumn', '=', 'myvalue')
    ->delete();
```

### execute($sql, $params = false)
Execute the given SQL query using optional parameters
```
$foo->execute($myquery);
$foo->execute(
    "SELECT * FROM mytable WHERE mycol = :myparam",
    ['myparam' => 'myvalue']
);
```