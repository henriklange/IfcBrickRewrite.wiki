This application consists of 5 classes:
Rewrite: the main runtime class that reads one file and writes another
EntityContainer: the class that holds data between the formats
IfcFactory: a class that populates EntityContainers with data from IFC files
IfcEntityFactory: a helper class for IfcFactory that parses IFC files with a single method per type of IFC data (definition)
BrickFactory: a factory class that writes data from EntityContainer into a Java String, which it returns to Rewrite.

IfcEntityFactory and BrickFactory are both based on Reflection, and so each method added to these classes will be run as part of the translation process if they follow the naming conventions used for the application:

**IfcEntityFactory:**
  When a line in an ifc file starts with a definition, a method with the same name as the definition is called.
  Example: #32 =ifcroof(attributes...);
  this example has the following data:
    id: 32
    definition: ifcroof
  and calls the method ifcroof:
    public EntityCollection ifcroof(int id, String line, EntityCollection entityCollection){
        entityCollection.roofs.put(id, "roof" + id);
        return entityCollection;
    }

These methods must be named in all lower case letters and accept and return the exact arguments given in the example method above. Data is stored in the EntityCollection that is passed to it and returned from it.

**BrickFactory**
  A method starting with the word "write" will always be called when writing the file Brick file.
  Example: 

    public String **write**Buildings(EntityCollection entityCollection){
        
        String turtle = "";
        
        ...
        return turtle;
    }

  The method must accept an EntityCollection as argument and return a string, which will the automatically be added to the output Brick file.
  