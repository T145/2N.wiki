<!--In order to serialize a game object, the game state is saved as a string to be persisted through game sessions. This string is represented in XML format. An extra interface (`IGameData`) is used to provide a coherent interface for where serialization should occur.-->

# Writing
A game object is saved as a string in an XML format using XML encoding extension helper methods. 
```csharp
string dataStr = gameObj.XmlSerializeToString();
```

# Reading
Through these same helper methods, we can read back our object from the XML encoded string. By simply using the following call and assigning the returned, configured object to a variable, we'll have our old object back:
```csharp
var gameObj = dataStr.XmlDeserializeFromString<GameObjType>();
```