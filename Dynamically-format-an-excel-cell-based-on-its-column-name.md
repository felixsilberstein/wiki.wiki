if you create a map of column names to a methods of a custom MyClass class such as:

The custom class MyClass:
```java
class MyClass {
public void processDate(HSSFCell theCell) {
  // Reusable custom logic for Date
}

public void processOtherField(HSSFCell theCell) {
  // Reusable custom logic for OtherField
}
```
In your client class or in a global definition:
```java
Map<String, java.lang.reflect.Method> columnsMap ...
columnsMap.put("Date", MyClass.class.getMethod("processDate", HSSFCell.class);
```
Then in your loop code could look something like:
```java
HSSFCell theCell;
    MyClass myClassInstance = MyClass.newInstance();
    for row : rows
        for c : columns
            theCell = ... (get the cell)
            columnsMap.get(c).invoke(myClassInstance, theCell);
```
All the logic will be defined in the MyClass, which can be called when and where ever you need to, not just for this specific case.
