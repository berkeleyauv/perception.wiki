![Dataflow image should be here](https://github.com/berkeleyauv/perception/blob/vis/wiki/flowchart.png)

In order to start up the visualizer, run the command 
`python3 vis.py [ --data <datasource> ] --algorithm <algorithm_path>`.
If no <datasource> is specified, it will default to the webcam.

Example: `python3 vis.py --data ../datasets/video.mp4 --algorithm ../tasks/Gate/mldetect.py`

Every algorithm module should include a class that extends `TaskPerceiver`, and in turn, implements the
`analyze(frame, debug)` function. `frame` is of type numpy.ndarray (an image) and `debug` is of type boolean. If debug is True, the function should return a list of intermediate frames which the debugging GUI will display. Otherwise, the function should return only information useful to the ROS dataflow.

The Algorithm ROS Wrapper box represents a ROS node.