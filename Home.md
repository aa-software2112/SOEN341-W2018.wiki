Welcome to the SOEN341-W2018 wiki!

Acceptance Testing can be found on this google drive excel spreadsheet -- > [Acceptance Test Spreadsheet](https://docs.google.com/spreadsheets/d/1EdMpzWzBrjBERlcQS7f6M40uIbNsTIzrdbNCPhPfC3E/edit?usp=sharing)

The language style used is a mixture of both Module and Chain of Responsibility ([pattern list + description](http://jstherightway.org/#patterns)). Each page of the website is served through imported, custom written modules for the sake of organization, and each request by the front-end activates a Chain of Responsibility by initially running a function responsible for cookie checking, and then sequentially running functions that are responsible for returning a response with the help of asynchronous calls.

![block diagram](SOEN341-W2018/master/blockDiagram/block_diagram.png)

![Block Diagram](https://raw.githubusercontent.com/aa-software2112/SOEN341-W2018/master/blockDiagram/block_diagram.png)