#### Potential problems/incompatibilities and solutions:

1) Some versions of **RivaTuner Statics Server** are known to cause Larkator to fail for unknown reasons. To avoid the issue an exception must be added to RivaTuner to avoid interfering with Larkator.

#### Previous

1) ~~Larger saved arks cause ark-tools to generate an **OutOfMemory** error. To avoid this the memory allocated to ark-tools.exe must be upped. To achieve this, create a simple text file in the same directory as *ark-tools.exe* and call it *ark-tools.l4j.ini*. It should contain only the text `-Xmx4G`~~