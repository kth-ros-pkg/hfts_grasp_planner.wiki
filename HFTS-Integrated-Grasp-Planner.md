## Parameters

The default parameters for the HFTS Integrated Grasp Planner can be modified in:

```htfs_grasp_planner/config/integrated_hfts_params.yaml```


## How to launch the HFTS Integrated Grasp Planner node

```
roslaunch hfts_grasp_planner start_integrated_hfts_planner.launch
```

Once this node is running, you can issue planning by calling the service ```/hfts_integrated_planner_node/plan_fingertip_grasp_motion```. An example on how to do this, via direct ROS service call:

```
rosservice call /hfts_integrated_planner_node/plan_fingertip_grasp_motion "object_identifier: 'bunny'
model_identifier: 'bunny'
point_cloud:
  header:
    seq: 0
    stamp: {secs: 0, nsecs: 0}
    frame_id: ''
  points:
  - {x: 0.0, y: 0.0, z: 0.0}
  channels:
  - name: ''
    values: [0]
start_configuration:
  header:
    seq: 0
    stamp: {secs: 0, nsecs: 0}
    frame_id: ''
  name: ['iiwa.joint0','iiwa.joint1', 'iiwa.joint2', 'iiwa.joint3', 'iiwa.joint4', 'iiwa.joint5', 'iiwa.joint6', 'scissor_joint', 'finger_2_joint_1']
  position: [0, 0, 0, 0, 0, 0, 0, 0.0, 0.5]
  velocity: [0]
  effort: [0]
object_pose:
  header:
    seq: 0
    stamp: {secs: 0, nsecs: 0}
    frame_id: ''
  pose:
    position: {x: 0.8, y: 0.8, z: 0.8}
    orientation: {x: 0.0, y: 0.0, z: 0.0, w: 0.0}"
```

If planning a grasp was succesful, you should receive a message containing a ```hand-arm path/trajectory``` to a grasping configuration and some additional information. See the service definition in ```hfts_grasp_planner/srv/PlanGraspMotion.srv``` for more details.

