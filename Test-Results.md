## Octomap construction time estimation
### Test 1

1. The following table shows the time for constructing the Octomap in different resolutions.

| Octomap             |        |        |         |         |         |         |
| --------------------|--------|--------|---------|---------|---------|---------|
| Resolution (m)      | 0.05   | 0.04   | 0.03    | 0.02    | 0.01    | 0.005   |
| Time (s)            | 8.4195 | 9.6210 | 13.6482 | 20.0672 | 33.2846 | 67.9011 |
| Octree size (nodes) | 1522   | 2356   | 4153    | 9339    | 41661   | 218654  |

2. The input point cloud:

|![][pc]|
|-------|

```
The point cloud is got by Ensenso camera, the resolution is 1024×1280
```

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
