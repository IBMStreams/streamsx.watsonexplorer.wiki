# PushDocument Operator

This operator will use the Watson Explorer Content Analytics Admin v2.0 API to push text content into a collection. This operator will make use of the `/collections/indexer/document/add/text` and `/collections/indexer/document/add/file` APIs. The operator will require a username and password with admin access in order to push documents into the collection. 

The remainder of this document will outline the operator's external API and provide some explanation around design decisions. 

## API

### Parameters

The following table outlines the parameter specific to this operator: 

| Name | Description | Required/Optional | Default |
| --- | --- | :---: | --- |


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
| 

### Input Ports

### Output Ports

### Error handling

## Attribute-to-Field Mapping

