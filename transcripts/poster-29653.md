# Poster 29653

- Kind: Poster
- Talk page and recording: https://iclr.cc/virtual/2025/poster/29653

> Transcript of the talk's recording (session_asr), made by speech recognition or taken from the host's captions. It may contain errors. The words are the speakers'; listen to the recording on the talk's page before quoting it.

Hi, I'm Jiang Junzhe, and I'd like to share our J.S. Leda. Leda Novel Synthesis has emerged as a novel task within Leda simulation, offering valuable simulated point cloud data from novel viewpoints to aid in autonomous driving systems.
However, existing lidar NVS methods typically rely on narrow reading fields as their 3D representation, which incurs significant computational costs in both training and rendering. So to address this challenge, we propose JS-LiDAR, a novel framework for generating realistic LiDAR point clouds with panoramic Gaussian splatting.
Our approach employs 2D Gaussian primitives with periodic vibration properties, allowing for precise geometrical reconstruction of both static and dynamic elements in driving scenarios.
We further introduce a novel panoramic rendering technique with explicit re-splat intersection, guided by panoramic lidar separation. Extensive experiments on Katy and Nusense demonstrate the superiority of our method in terms of quantitative metrics.
with your quality as well as training and rendering efficiency.
Chess data is based on 2D Gaussian primitives with periodic vibration properties, allowing for dynamic modeling of position and opacity along with accurate geometry. At a given time step, Gaussian's queries in a state and utilize the proposed
A panoramic Gaussian splatting technique to render panoramic maps of depths, rich drop, and intensity. For each ray and Gaussian primitive, we calculate their intersection to obtain the depth and opacity, ensuring more geometrically consistent rendering.
The results are subsequently refined by a real -trained unit to further enhance the quality of the print code. Our method employs tail -based sorting and rendering. For panoramic remapping, maps, we first transform the spherical coordinate system into the pixel coordinate system.
The pixel map is then divided into small tiles, and within each tile gaussian primitives are sorted based on their distance to the lidar origin. During pixel rendering, the opacity and depth are computed by calculating the intersection between the ray and the gaussian primitive, and the table shows our superiority in terms of metrics.
And the picture shows our visual quality. Thanks. And here is our project page.
