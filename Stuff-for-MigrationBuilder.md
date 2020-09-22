This part here when added onto a columnBuilder will get the column to auto generate a value according to the IdentityColumn generation method

```.Annotation("SqlServer:ValueGenerationStrategy", SqlServerValueGenerationStrategy.IdentityColumn);```