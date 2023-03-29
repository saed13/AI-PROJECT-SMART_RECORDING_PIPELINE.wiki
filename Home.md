TOPIC 1: SMART RECORDING PIPELINE
+ Description:
1. The goal of this task is to build a smart triggering pipeline for a recording system, to reduce the absolute amount of data collected, by
only capturing „interesting“ data. This is done, by recordings only scenes, which are either unexpected or outright dangerous.
2. Our main focus is on test drives for AD/ADAS. In order to identify relevant situations for these use cases, we need at least a subset of
the same functionality.
3. Safety, real time performance or computational efficiency is not in focus.
4. We recommend working on open datasets or simulators to guarantee frictionless development.
+ Datasets: a2d2, nuscenes, BDD100k, ...
+ Simulators: Carla, Nvidia Drive Sim, ...
+ Potential subtasks:
1. Build Detection, Pose Estimation, Tracking, Trajectory estimation/prediction pipeline using existing algorithms and models
2. Build Lane, Road markings, Street Sign, Traffic Light detection pipeline from existing algorithms/models
3. Build a model for Highlevel description/representation of scenes to ease the classification, grouping and identification of scenes for
humans
4. Build a highlevel model to identify traffic rule violations based on trajectories of traffic participants as well as the context (street signs,
trafic lights, road markings,...)
5. Identify potential dangerous situations (confusing road routing, obscured crossings, ...)


[topic1.pdf](https://github.com/saed13/AI-PROJECT-SMART_RECORDING_PIPELINE/files/11099368/topic1.pdf)
