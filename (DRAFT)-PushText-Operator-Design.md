# PushText Operator

This operator will use the Watson Explorer Content Analytics Admin v2.0 API to push text content into a collection. This operator will make use of the `/collections/indexer/document/add/text` and `/collections/indexer/document/add/file` APIs. The operator will require a username and password with admin access in order to push documents into the collection. 

The remainder of this document will outline the operator's external API and provide some explanation around design decisions. 

## API

### Parameters

The following table outlines the parameter specific to this operator: 

| Name | Description | Required/Optional | Default |
| --- | --- | :---: | --- |
| textAttr | Specifies the attribute that contains the text content to push to the collection. If this operator is not specified, then the input tuple must contain a string attribute with the name `text`. | `Optional` | *text* |
| fieldMapAttr | Specifies an attribute that contains a JSON string of field mappings to values. The format of this string should be: `{"fieldname1":"field value1", "fieldname2":"field value2"}`. This parameter cannot be specified if the **indexAttributeList** parameter is specified. | `Optional` | |
| indexAttributeList | Specifies a list of attributes that should be mapped to index fields when pushing the text content to the collection. The field names will be set based on the names of the attributes included in the list (i.e. attribute *firstName* will be mapped to an index field called "firstName"). This parameter cannot be specified if the **fieldMapAttr** parameter is specified. | `Optional` | |
| missingFieldPolicy | Specifies the policy to apply if the mapped fields are missing. This parameter is ignored if the neither the **indexAttributeList** or **fieldMap** parameters are specified. The following policy options are available: <br /><br /><ul><li>**Ignore** - If this policy is set, the operator will not check if the fields exist prior to pushing the text content. <li>**Warning** - If this policy is set, the operator will check if the fields exist prior to pushing the text content and log a warning if any fields are missing. <li>**Error** - If this policy is set, the operator will check if the fields exist prior to pushing the text content. If any fields are missing the operator will throw an exception and terminate.</ul> | `Optional` | `Error` |


The following tables outlines the parameters general parameters that available in all of the operators, including this one: 

| Name | Description | Required/Optional | Default |
| --- | --- | :---: | --- |
| host | Specifies the name of the host to use when executing the REST API calls. | `Required` | |
| port | Specifies the port number to use when executing the REST API calls. | `Required` | |
| username | Specifies the username to use when executing the REST API calls. | `Required` | |
| password | Specifies the password to use when executing the REST API calls. | `Required` | |
| collectionName | Specifies the name of the collection that the REST API callshould run against. This parameter cannot be set if the **collectionNameAttr** parameter is specified. | `Optional` | |
| collectionNameAttr | "Specifies the name of the input attribute that contains the collection that the REST API call should run against. This parameter cannot be set if the **collectionName** parameter is specified." | `Optional` | `collectionName` |
| outputFormat | Specifies the output format that the results should be returned as. By default, most REST API calls will return the results in XML. Valid values depend on the specific REST API call being made, however `application/xml` and `application/json` are generally supported by all REST API calls. | `Optional` | `application/xml` |
| resultAttrName | Specifies the name of the output attribute that should be populated with the results. The output attribute type should be *rstring*. If this parameter is not specified, the operator will look for an output attribute named *result* | `Optional` | `result` |

### Input Ports

This operator will have the following input ports: 

| Input Port # | Description |
| :---: | --- | 
| 0 | This input port will accept a tuple containing any number of attributes. If the **testAttr** parameter is not specified, then the input schema must have an attribute named *text* that contains the text content to push to the collection. Other attributes may be mapped to fields using the **indexAttributeList** parameter. |

### Output Ports

This operator will not have any output ports.


### Error handling

## Attribute-to-Field Mapping

