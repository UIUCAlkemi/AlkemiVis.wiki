Welcome to the AlkemiVis wiki!

Here's some initial information about the data set from Dr. Ming Jiang at LLNL:

> This folder contains a zipped file called: decisiontrees.zip. The zipped folder contains 11 sample decision trees that we generated from the machine learning output that we ran from our simulation data. Each tree corresponds to a time step from the simulation: 1, 1000, 2000, … For each tree, we output using the GraphViz dot format, and we visualize the dot file as a pdf.

>I'll get into more detail about how we set up the machine learning at a later time. For now, let's just focus on the data. The good news is that each tree is relatively small: 100-1000 nodes. So tools like D3.js works just fine for them. We do, however, have lots of trees. 

>Below is a list of things we would like to do with this data:

>1) Display individual trees and allow user to navigate. Even the current trimmed trees are getting difficult to display using a static pdf.

>2) There are a total of 13 features (mesh quality metrics) that we performed the machine learning on. So each node of a tree is just one of the 13 features, and the value at which a split is made for that feature. In that sense, we want to compare two trees visually and allow users to explore their side-by-side differences.

>3) What visual metaphors can we use to summarize the trees so that their differences can be clear to the user?

>4) What pre-processing steps we can do on the trees, and there can be a tree for each time step (we have 50K time steps for the small simulation), in order to help us organize the trees? For example, can we cluster them based on similarities? 