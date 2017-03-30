## Connecting Sources to Gain Nodes
As per the diagrams, I hope to connect the sample channels and looper channel to a gain input and also chain both of those to a master gain input.

### Looper Gain
The looper gain chain is pretty cut-and-dry. The looper buffer is connected to gain node and that gain node is connected to the system output.
The looper gain has a range input from 0 to 1. It steps the value by 0.1 and is working correctly.

### Sample Gain
The sample gain chain is proving difficult. Currently each sample has its own buffer and is played consecutively. This poses a problem because a gain node has only a single input. I am currently looking into options for this. 