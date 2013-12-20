The example of video event detection shows how we can use MapReduce (using [mrjob](http://pythonhosted.org/mrjob/) to run Hadoop jobs) on a cluster of nodes. This work was done in collaboration with [Penporn Koanantakool](http://kaewgb.com/) from UC Berkeley. 

## Installation
1. Install [Hadoop](http://hadoop.apache.org/) on your cluster.
2. Install [PyCASP](https://github.com/egonina/pycasp/wiki).
3. Install the [mrjob package](https://pypi.python.org/pypi/mrjob/0.2.8). For more detailed instructions see steps 15 and 16 [here](https://docs.google.com/document/d/1-HRbmY7ZPhz59UjSn5phu9TvjUCG2jlu5BCg7U4eUSQ/edit#heading=h.3z8sc6o1ukiq).

## Running MapReduce with PyCASP
See the [video event detection app example](https://github.com/egonina/pycasp/tree/master/mapreduce):

1. First, we create a `mapper()` function, in our case it takes a video file name and calls the diarizer code on the file (using the `cluster.py` code for [speaker diarization](https://github.com/egonina/pycasp/tree/master/examples/diarizer)). See the [code here](https://github.com/egonina/pycasp/blob/master/mapreduce/cluster_map.py). 

2. Then we create a `main()` function to setup the mrjob parameters and call the mapper function. See [code example](https://github.com/egonina/pycasp/blob/master/mapreduce/cluster_main.py).

That's it! Once the environment is setup, you should be able to run the main function on the cluster. Each node will the execute the `mapper()` function, in our case the `diarize()` function in cluster.py.

In our video event detection system, we need to create a config file for each diarizer job, [here is the code](https://github.com/egonina/pycasp/blob/master/mapreduce/aladdin_config_gen.py) for that pre-processing step.  

