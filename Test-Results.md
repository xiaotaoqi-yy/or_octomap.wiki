## Octomap construction time estimation
### Test 1
```
The point cloud is got by Ensenso camera, the resolution is 1024×1280
```
1. The following table shows the time for constructing the Octomap in different resolutions.

| Octomap             |        |        |         |         |         |         |
| --------------------|--------|--------|---------|---------|---------|---------|
| Resolution (m)      | 0.05   | 0.04   | 0.03    | 0.02    | 0.01    | 0.005   |
| Time (s)            | 8.420  | 9.621  | 13.648  | 20.067  | 33.285  | 67.901  |
| Octree size (nodes) | 1522   | 2356   | 4153    | 9339    | 41661   | 218654  |

2. The input point cloud:

|![][pc]|
|-------|

[pc]:https://github.com/xiaotaoqi-yy/or_octomap/blob/master/tests/images/point_cloud_scale_1.0/input_point_cloud.png

3. The following images show the resulted Octomap in rviz:

|![][img1]|![][img2]|
|---|---|
|resolution=0.05|resolution=0.04|
|![][img3]|![][img4]|
|resolution=0.03|resolution=0.02|
|![][img5]|![][img6]|
|resolution=0.01|resolution=0.005|

[img1]:https://github.com/xiaotaoqi-yy/or_octomap/blob/master/tests/images/point_cloud_scale_1.0/octomap_resolution_0.05.png
[img2]:https://github.com/xiaotaoqi-yy/or_octomap/blob/master/tests/images/point_cloud_scale_1.0/octomap_resolution_0.04.png
[img3]:https://github.com/xiaotaoqi-yy/or_octomap/blob/master/tests/images/point_cloud_scale_1.0/octomap_resolution_0.03.png
[img4]:https://github.com/xiaotaoqi-yy/or_octomap/blob/master/tests/images/point_cloud_scale_1.0/octomap_resolution_0.02.png
[img5]:https://github.com/xiaotaoqi-yy/or_octomap/blob/master/tests/images/point_cloud_scale_1.0/octomap_resolution_0.01.png
[img6]:https://github.com/xiaotaoqi-yy/or_octomap/blob/master/tests/images/point_cloud_scale_1.0/octomap_resolution_0.005.png

### Test 2
```
The point cloud is got by Ensenso camera, the resolution is 256×320
```
1. The following table shows the time for constructing the Octomap in different resolutions.

| Octomap             |        |        |         |         |         |         |
| --------------------|--------|--------|---------|---------|---------|---------|
| Resolution (m)      | 0.05   | 0.04   | 0.03    | 0.02    | 0.01    | 0.005   |
| Time (s)            | 0.634  | 0.650  | 1.004   | 1.194   | 2.293   | 6.376   |
| Octree size (nodes) | 1810   | 3030   | 5421    | 11415   | 48904   | 209285  |

2. The input point cloud:

|![][pc-1]|
|-------|

[pc-1]:https://github.com/xiaotaoqi-yy/or_octomap/blob/master/tests/images/point_cloud_scale_0.25/input_point_cloud.png

3. The following images show the resulted Octomap in rviz:

|![][img1-1]|![][img2-1]|
|---|---|
|resolution=0.05|resolution=0.04|
|![][img3-1]|![][img4-1]|
|resolution=0.03|resolution=0.02|
|![][img5-1]|![][img6-1]|
|resolution=0.01|resolution=0.005|

[img1-1]:https://github.com/xiaotaoqi-yy/or_octomap/blob/master/tests/images/point_cloud_scale_0.25/octomap_resolution_0.05.png
[img2-1]:https://github.com/xiaotaoqi-yy/or_octomap/blob/master/tests/images/point_cloud_scale_0.25/octomap_resolution_0.04.png
[img3-1]:https://github.com/xiaotaoqi-yy/or_octomap/blob/master/tests/images/point_cloud_scale_0.25/octomap_resolution_0.03.png
[img4-1]:https://github.com/xiaotaoqi-yy/or_octomap/blob/master/tests/images/point_cloud_scale_0.25/octomap_resolution_0.02.png
[img5-1]:https://github.com/xiaotaoqi-yy/or_octomap/blob/master/tests/images/point_cloud_scale_0.25/octomap_resolution_0.01.png
[img6-1]:https://github.com/xiaotaoqi-yy/or_octomap/blob/master/tests/images/point_cloud_scale_0.25/octomap_resolution_0.005.png