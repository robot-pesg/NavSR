# NavSR Datasheet

[Downloads and sequence list](README.md) · [License](LICENSE) · [Report a data issue](https://github.com/robot-pesg/NavSR/issues)

NavSR supports service robot localization, mapping, depth estimation and semantic segmentation. It covers 24 runs (15.9 km) recorded in Shanghai, China, in October 2022. The accompanying paper describes acquisition and calibration (Sections 3.1-3.3), event simulation (Section 3.4) and ground-truth generation (Section 3.5).

## Download sizes

| Site | Recording dates | Runs | VLIO bags |
| --- | --- | ---: | ---: |
| Indoor · SJTU office buildings | Oct 10 and 17 | 10 | 266.8 GB |
| Outdoor · Yulan Residential Area | Oct 8, 9 and 17 | 14 | 386.8 GB |
| **Total** | | **24** | **653.6 GB** |

The subtotal uses rounded VLIO sizes from Table 3. The full download size, including separate image archives, annotations and other bags, has not been verified. For depth estimation or segmentation alone, download the corresponding PNG pairs directly.

<details>
<summary><strong>Per-sequence download sizes and recording details (24 VLIO bags)</strong></summary>

| Sequence | Start date and time | Size (GB) | Length (m) | Duration (s) | Conditions |
| --- | --- | ---: | ---: | ---: | --- |
| `I_1010_00` | 2022-10-10 21:28:30 | 24.3 | 530.8 | 481.7 | Night, Low Light, Dark, Sharp Turn, Return Path |
| `I_1010_01` | 2022-10-10 21:39:03 | 25.0 | 579.8 | 499.2 | Night, Low Light, Sharp Turn, Return Path |
| `I_1010_02` | 2022-10-10 21:50:28 | 26.3 | 615.6 | 516.5 | Night, Low Light, Sharp Turn, Wheel Slippage |
| `I_1010_03` | 2022-10-10 22:01:18 | 41.7 | 923.8 | 808.2 | Night, Low Light, Dark, Sharp Turn, Wheel Slippage |
| `I_1010_04` | 2022-10-10 22:18:25 | 13.8 | 316.9 | 280.9 | Night, Low Light |
| `I_1017_00` | 2022-10-17 15:22:55 | 15.5 | 349.5 | 326.9 | Afternoon, HDR, Sharp Turn, Wheel Slippage |
| `I_1017_01` | 2022-10-17 15:30:03 | 16.7 | 407.2 | 335.7 | Afternoon, HDR, Dynamic |
| `I_1017_02` | 2022-10-17 15:37:44 | 45.0 | 1106.1 | 869.2 | Afternoon, Low Light, HDR, Sharp Turn |
| `I_1017_03` | 2022-10-17 15:53:54 | 27.0 | 680.2 | 531.1 | Afternoon, Low Light, HDR, Sharp Turn, Return Path |
| `I_1017_04` | 2022-10-17 16:08:37 | 31.5 | 791.9 | 610.1 | Afternoon, Low Light, HDR, Sharp Turn |
| `O_1008_00` | 2022-10-08 13:33:21 | 25.9 | 665.8 | 511.4 | Afternoon, Sports Field |
| `O_1008_01` | 2022-10-08 14:08:31 | 36.6 | 952.1 | 721.5 | Afternoon, HDR, Narrow Path |
| `O_1008_02` | 2022-10-08 14:22:57 | 36.3 | 932.4 | 710.9 | Afternoon, HDR |
| `O_1009_00` | 2022-10-09 14:58:41 | 34.1 | 835.6 | 709.1 | Afternoon, HDR, Sports Field, Sharp Turn |
| `O_1009_01` | 2022-10-09 15:13:13 | 39.7 | 977.1 | 778.9 | Afternoon, Sports Field, Narrow Path |
| `O_1009_02` | 2022-10-09 15:51:44 | 39.6 | 945.9 | 788.0 | Afternoon, Sports Field |
| `O_1009_03` | 2022-10-09 16:16:37 | 37.9 | 911.1 | 744.1 | Afternoon, HDR, Narrow Path |
| `O_1017_00` | 2022-10-17 11:38:18 | 10.9 | 266.9 | 244.6 | Noon, HDR, Crowd, Dynamic |
| `O_1017_01` | 2022-10-17 11:44:17 | 18.6 | 465.8 | 387.7 | Noon, Crowd, Dynamic |
| `O_1017_02` | 2022-10-17 11:52:32 | 22.8 | 545.6 | 465.8 | Noon, Crowd, Dynamic |
| `O_1017_03` | 2022-10-17 12:02:55 | 25.3 | 637.2 | 514.5 | Noon, Crowd, Dynamic |
| `O_1017_04` | 2022-10-17 12:19:53 | 20.8 | 532.2 | 419.6 | Noon, Crowd, Dynamic |
| `O_1017_05` | 2022-10-17 12:37:26 | 15.8 | 400.9 | 340.8 | Noon, Sports Field |
| `O_1017_06` | 2022-10-17 12:45:07 | 22.5 | 566.1 | 455.6 | Noon, Narrow Path, Sports Field |
| **Total** | **24 sequences** | **653.6** | **15,936.5** | **13,052.0** | |

</details>

## Directory structure

The tree follows the logical groups in Fig. 9. Mirror folders and archive wrappers may differ. Only the three starred bag suffixes below are filename patterns. Other entries describe the file contents.

```text
NavSR
├── Indoor Data
│   ├── VLIO Data       *VLIO.bag
│   ├── LIO Data        *LIO.bag
│   ├── Image Data      ZIP containing TIFF frames
│   ├── Image Time      TXT
│   ├── Pose GT         ROS bag
│   └── Event Data      *ESVIO.bag
├── Outdoor Data        same product groups as Indoor Data
├── Depth Data
│   ├── Image           PNG
│   └── Label           PNG
├── Segmentation
│   ├── Image           PNG
│   └── Mask            PNG
├── Calib Param
│   ├── Camera and IMU intrinsics
│   └── Sensor extrinsics
└── Config Files        algorithm-specific settings
```

A sequence ID such as `O_1017_03` identifies an outdoor run on October 17, 2022, with run index `03`. The pattern is `<I or O>_<MMDD>_<index>`. Preserve leading zeros. Use the full ID when matching products across directories.

## File formats

| Group | File or subfolder | Contents and usage |
| --- | --- | --- |
| Indoor / Outdoor | `*VLIO.bag` | Stereo RGB and monochrome images at 960 × 600 and 10 Hz, LiDAR and IMU measurements |
| Indoor / Outdoor | `*LIO.bag` | LiDAR and IMU measurements without images. Exclude `*VLIO.bag` when matching this suffix. |
| Indoor / Outdoor | `*ESVIO.bag` | Simulated stereo events at 960 × 600. Read timestamps from individual events. |
| Indoor / Outdoor | Image Data · ZIP | TIFF frames from four independent cameras at 1920 × 1200 and 40 Hz |
| Indoor / Outdoor | Image Time · TXT | Match frames by camera and acquisition time. Frame indices differ between the 40 Hz and 10 Hz streams. |
| Indoor / Outdoor | Pose GT · ROS bag | Map-referenced 6-DoF robot poses. Use this trajectory for evaluation. The `/odom` topic carries wheel odometry. |
| Depth Data | Image / Label · PNG | Over 24,000 left RGB images paired with semi-dense depth maps. Preserve native label precision and exclude invalid pixels. |
| Segmentation | Image / Mask · PNG | Over 2,000 annotated images. Preserve integer class indices and resize masks with nearest-neighbor interpolation. |
| Calib Param | Intrinsics / Extrinsics | Select the matching camera resolution and IMU. Check transform direction before projecting points. |
| Config Files | Algorithm settings | Check local paths, topics and sensor frames before running a baseline. |

**Time alignment.** Use the camera identifier and acquisition timestamp to pair frames. For consecutive frames from one camera, the nominal interval is 25 ms in the TIFF archive and 100 ms in the VLIO bag. Check the TXT column order, time origin and units before comparing with ROS message timestamps.

## ROS topics

Run `rosbag info FILE.bag` to inspect the topics available in each bag.

| ROS topic | Message type | Nominal rate | Source |
| --- | --- | ---: | --- |
| `/dalsa_color/left/image_raw` | `sensor_msgs/Image` | 10 Hz | Left DALSA C1930 RGB |
| `/dalsa_color/right/image_raw` | `sensor_msgs/Image` | 10 Hz | Right DALSA C1930 RGB |
| `/dalsa_gray/left/image_raw` | `sensor_msgs/Image` | 10 Hz | Left DALSA M1930 monochrome |
| `/dalsa_gray/right/image_raw` | `sensor_msgs/Image` | 10 Hz | Right DALSA M1930 monochrome |
| `/velodyne_points` | `sensor_msgs/PointCloud2` | 10 Hz | Velodyne VLP-16 |
| `/livox/lidar` | `livox_ros_driver/CustomMsg` | 10 Hz | Livox Avia |
| `/livox/imu` | `sensor_msgs/Imu` | 200 Hz | Livox onboard BMI088 |
| `/imu/data` | `sensor_msgs/Imu` | 400 Hz | Xsens MTi-680G |
| `/odom` | `nav_msgs/Odometry` | 200 Hz | Scout wheel odometry |
| `/davis_left` | `dvs_msgs/EventArray` | Asynchronous | Left v2e stream, 960 × 600 |
| `/davis_right` | `dvs_msgs/EventArray` | Asynchronous | Right v2e stream, 960 × 600 |

Check `sensor_msgs/Image.encoding` before decoding pixels. Livox point clouds use a custom message type. For event streams, use the timestamp of each event rather than the packet arrival time.

## Calibration parameters

| File group | Parameters to check | Application |
| --- | --- | --- |
| Camera intrinsics | Image size, focal lengths, principal point and distortion model | Select the camera and resolution used by the input image. |
| IMU intrinsics | Noise and bias parameters for the selected IMU | Keep Xsens and Livox parameters separate. |
| Extrinsics | Source and destination frames, rotation and translation | Verify transform direction before composing or inverting transforms. |
| Algorithm configurations | Topic names, paths, frames and sensor settings | Adjust local paths and compare the configured topics with the bag inventory. |

The four physical cameras have distinct intrinsics and viewpoints. For depth projection, use the left RGB camera model and verify that the extrinsic transform maps points from the LiDAR frame into that camera frame.

## Annotation formats

### Pose reference

Pose references are obtained by registering the robot's LiDAR observations to a survey map. Inspect the pose message definition and frame identifiers before transforming a trajectory. Confirm the tracked body frame, parent frame, transform direction and quaternion order before exporting a flat text file. A pose in the survey frame is not automatically the pose of the left camera.

### Depth maps

Each sample pairs an image PNG with a semi-dense depth PNG projected into the **left RGB camera**. Depth is derived from 11 consecutive dual-LiDAR frames. The nearest projected point is retained at overlapping pixels.

Read the depth PNG in its native precision. Do not normalize it as an RGB image. Determine the stored units, scale and invalid-pixel convention before computing metric depth or evaluation scores. Do not infer a millimeter scale from a 16-bit image alone.

### Semantic masks

Each sample pairs a PNG image with a PNG mask. The mask encodes integer class indices from `0` to `N - 1` for a taxonomy with `N` categories. Preserve palette indices and use nearest-neighbor interpolation for mask resizing.

The 13 broad categories are building, door, ground, obstacle, other, person, rider, sign, sky, vegetation, vehicle, wall and window. **This alphabetical list does not define numeric IDs.** The paper also describes 45 fine-grained categories. Confirm the class mapping and any ignored labels for the selected masks before training or scoring.

**Metadata to verify.** The paper and README do not specify the TXT time units, pose topic and frame conventions, depth scale and invalid values, or semantic ID mapping. Check the downloaded metadata or contact the authors before evaluation.

## Evaluation and limitations

- **Depth.** The paper uses 16,500 training and 7,900 test samples. Each reference combines 11 LiDAR frames, including five future frames. Moving objects and occlusions can affect depth near boundaries.
- **Segmentation.** The paper uses a 70/30 train/test split. Reproducing either benchmark requires the original sample lists.
- **Localization.** The sites were surveyed around the recording dates. Later changes may affect localization on return visits. The archived maps represent the 2022 environments.

## Privacy, licensing and feedback

The original recordings contain unmasked faces and vehicle plates. Consent for public distribution is undocumented in the release materials. Please avoid identifying individuals and obscure recognizable faces and readable plates before sharing images or videos. Send privacy concerns or removal requests privately to [the corresponding author](mailto:lyzrose@sjtu.edu.cn) with the sequence, camera and timestamp.

NavSR is distributed under [CC BY-NC-SA 4.0](LICENSE). Please cite the NavSR paper and record the download date and file checksums. Report annotation errors through [GitHub Issues](https://github.com/robot-pesg/NavSR/issues) with the sequence ID, file path, frame or timestamp and expected correction. Keep identifiable imagery out of public reports.
