# PushText Operator

This operator will use the Watson Explorer Content Analytics Admin v2.0 API to push text content into a collection. This operator will make use of the `/collections/indexer/document/add/text` API. The operator will require a username and password with admin access in order to push documents into the collection. 

The remainder of this document will outline the operator's external API.

## API

### Parameters

The following table outlines the parameter specific to this operator: 

| Name | Description | Required/Optional | Default |
| --- | --- | :---: | --- |
| textAttr | Specifies the attribute that contains the text content to push to the collection. If this operator is not specified, then the input tuple must contain a string attribute with the name `text`. | `Optional` | *text* |
| documentIdAttr | Specifies the attribute containing the ID of the document that will created in the collection. If a duplicate document ID already exists in the collection, then the document content and fields will be replaced | `Required` | |
| fieldAttributeList | Specifies a list of attributes that should be mapped to index fields when pushing the text content to the collection. The field names will be set based on the names of the attributes included in the list (i.e. attribute *firstName* will be mapped to an index field called "firstName"). | `Optional` | |
| missingFieldPolicy | Specifies the policy to apply if the mapped fields are missing. This parameter is ignored if the neither the **indexAttributeList** or **fieldMap** parameters are specified. The following policy options are available: <br /><br /><ul><li>**Ignore** - If this policy is set, the operator will not check if the fields exist prior to pushing the text content. <li>**Warning** - If this policy is set, the operator will check if the fields exist prior to pushing the text content and log a warning if any fields are missing. <li>**Error** - If this policy is set, the operator will check if the fields exist prior to pushing the text content. If any fields are missing the operator will throw an exception and terminate.</ul> | `Optional` | `Error` |


The following tables outlines the parameters general parameters that available in all of the operators, including this one: 

| Name | Description | Required/Optional | Default |
| --- | --- | :---: | --- |
| host | Specifies the name of the host to use when executing the REST API calls. | `Required` | |
| port | Specifies the port number to use when executing the REST API calls. | `Required` | |
| username | Specifies the username to use when executing the REST API calls. | `Required` | |
| password | Specifies the password to use when executing the REST API calls. | `Required` | |
| collectionName | Specifies the name of the collection that the REST API callshould run against. This parameter cannot be set if the **collectionNameAttr** parameter is specified. If neither this parameter, nor the **collectionNameAttr** parameter are set, the operator will look for an attribute called "collectionName" and use the value provided by that attribute.  | `Optional` | |
| collectionNameAttr | "Specifies the name of the input attribute that contains the collection that the REST API call should run against. This parameter cannot be set if the **collectionName** parameter is specified." If neither this parameter, nor the **collectionName** parameter are set, the operator will look for an attribute called "collectionName" and use the value provided by that attribute. | `Optional` | `collectionName` |
| outputFormat | Specifies the output format that the results should be returned as. By default, most REST API calls will return the results in XML. Valid values depend on the specific REST API call being made, however `application/xml` and `application/json` are generally supported by all REST API calls. | `Optional` | `application/xml` |
| resultAttrName | This parameter is not used is ignored by this operator if set. | | |

### Input Ports

This operator will have the following input ports: 

| Input Port # | Description |
| :---: | --- | 
| 0 | This input port will accept a tuple containing any number of attributes. If the **testAttr** parameter is not specified, then the input schema must have an attribute named *text* that contains the text content to push to the collection. Other attributes may be mapped to fields using the **indexAttributeList** parameter. |

### Output Ports

This operator will not have any output ports.

### Error Handling

The operator will log a warning in the following cases: 

  * The **missingFieldPolicy** parameter is set to `Warning` 

The operator will log an error and terminate in the following cases: 

  * The **missingFieldPolicy** parameter is set to `Error`
  * The **collectionName** and **collectionNameAttr** parameters are not set and the input schema does not contain an attribute named *collectionName*.

### Attribute-to-Index Field Discussion

I have reviewed the Admin API and this appears to be straight-forward to implement. The only difficult part is how to do the mapping from tuple attributes to facets. The cleanest approach would have been to allow the user to specify a map as a parameter value. Unfortunately, Java operators do not support passing in maps as parameter values so a different solution will need to be used. 

Here are some possible solutions that could be implemented:

#### Solution 1 - List of attributes
In this solution, the operator would have a parameter that accepts a list of Tuple Attributes. The name of the tuple attribute would be taken as the facet name. 

For example, assume the following operator definition: 

```
My_Input_Stream = tuple<rstring docId, rstring docText, rstring firstname, rstring lastname>
...
() as AddDocOp = PushDocument(My_Input_Stream) {
  param
    facetAttributeList: firstname, lastname
}
```

Here, the operator is receiving a tuple with type `My_Input_Stream`. The parameter `facetAttributeList` specifies that attributes `firstname` and `lastname` should be mapped to facets. In this solution, the value of `firstname` and `lastname` would be mapped to facets called "firstname" and "lastname".

**PRO:** It is fairly easy for the user to specify which attributes to map to facets.
**CON:** This approach prevents the same attribute from being mapped to multiple facets. It also requires that the names of the attributes in the input schema must match the facet names in the WEX collection. This may require an upstream `Functor` to modify the input schema. This approach also prevents the user from hard-coding a facet to a string unless that string is passed in as an attribute. 

#### Solution 2 - Mapping attribute
In this solution, the user would need to create the mapping themselves in an upstream operator and pass that map in as an attribute. This doesn't really satisfy the requirement of having the operator do the mapping itself, but it's worth exploring since it gives the user fully control over how the mapping is done. 

For this to work, the user would likely need a `Custom` or `Functor` upstream where they would create an `rstring` value with this format: `{"facetname" : "facetvalue"}`. Psuedo-code in a `Custom` operator may look like this: 

```
(Output_Stream) = Custom(Input_Stream) {
  logic
    onTuple Input_Stream:
    {
      mutable map<rstring, rstring> my_map = {};
      insertM(my_map, "facet1", Input_Stream.attr1);
      insertM(my_map, "facet2", Input_Stream.attr2);
      
      submit({facets=(rstring)my_map, ...}, OutputStream));
    }
}
```

**PRO:** Gives the user full control over how the mapping is done.
**CON:** Not handled automatically by the operator. Requires the user to have an additional operator upstream in order to build this mapping. 

#### Solution 3 - Hybrid
This solution would actually implement both **Solution 1** and **Solution 2**. For simple scenarios where there is a direct mapping between attribute name and facet, the user can simply specify the attribute names in a parameter. Where the user needs more control over how attributes are mapped to facets, the operator can accept the full mapping as a single attribute. 

**PRO:** Doesn't introduce any restrictions and makes the mapping easy to do for simple cases. For complex cases, the user has full control over how that mapping is done. 
**CON:** May make the operator confusing to use, although this can be mitigated with good docs and examples. 

#### Solution 3a - Hybrid + Composite

Proposed by @chanskw via [Comment](https://github.com/IBMStreams/streamsx.watsonexplorer/issues/15#issuecomment-290729792)

What about a slightly modified solution (3)?

We will provide an operator that supports the facetAttributeList parameter. The operator will also support Solution(2) where we accept the map from the input stream. In addition, we provide a composite that takes a map as a parameter. The composite handles the mapping, creating the necessary functor / custom operators.

End user can use the operator as is.. using the facetAttributeList, or they can use the composite if they need more advanced mapping?