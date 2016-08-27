# Configuration 

In the program Class-path there should be **InMemory.properties** file which  should contains at least following configurations


`InMemory.TotSetIdCount=<NUMBER OF CONFIGURATIONS>`  
`InMemory.SetId_< CONFIG SEQ STARTING FROM 1>=<CONFIG ID>`  
`InMemory.product.maintainer=<MAINTAINER CLASS>`  
`InMemory.product.dataloader=<DATALOADER CLASS>`  


There could be additional configurations based on maintainer and data loader configuration .


This library uses **Log4j** as its default Logging application. Hence it can be configured in usual manner.