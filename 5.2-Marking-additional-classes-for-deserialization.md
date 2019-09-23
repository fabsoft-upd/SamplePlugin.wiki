## Marking additional classes for deserialization

Since all workflow plugins are required to be XML serializable/deserializable, any class that inherits a class defined by the API will automatically deserialized when necessary. However, there may become a point where a dependent class must also be deserializable. For this scenario, the class should implement the interface **IWizardSerializable**. There are no specific requirements for **IWizardSerializable** as it is only used to identify classes for deserialization.

