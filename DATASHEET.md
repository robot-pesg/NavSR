# NavSR Datasheet

NavSR consists of 24 sequences
covering 15.9 km of trajectories and includes challenging conditions such as varying illumination, low
texture, long corridors, narrow pathways, and dynamic objects.

## Download options

**Both platforms provide the complete dataset.** Choose one platform. OneDrive splits the files across two links because of storage limits.

| Download link | Contents |
| --- | --- |
| [Baidu Netdisk](https://pan.baidu.com/s/17-IzK49Z2jUOLf9CnDvGkg?pwd=6xh6) · Code `6xh6` | Full dataset in one folder (1.94 TiB) |
| [OneDrive 1 · VLIO only](https://1drv.ms/f/c/9cfa2a0dfa619718/EhFkvDP4uO1LqjM0d6yIbMwBddjVVNnTQMi8SsH7KmQl4g?e=5fDaKR) | All 24 VLIO bags (653.6 GiB) |
| [OneDrive 2 · All other files](https://1drv.ms/f/c/3360ed9dce4da53c/IgCjgWX-kRTdSLrv2q9Wkqz2AY9AZMnLDFU8qgsRQdvg8Lg?e=nQPKXl) | LIO, events, original images, timestamps, reference poses, calibration, configurations, depth and segmentation |

For a full OneDrive download, use **both links**. For VLIO trajectory evaluation, get the recording from **OneDrive 1** and its reference poses and calibration from **OneDrive 2**.

## What should I download?

| Task | Files to select | OneDrive | Total download size |
| --- | --- | --- | ---: |
| [Visual or multimodal SLAM](#navigation-sequences) | 24 `*_VLIO.bag` files | [1](https://1drv.ms/f/c/9cfa2a0dfa619718/EhFkvDP4uO1LqjM0d6yIbMwBddjVVNnTQMi8SsH7KmQl4g?e=5fDaKR) | **653.6 GiB** |
| [LiDAR–inertial SLAM](#navigation-sequences) | 24 `*_LIO.bag` files | [2](https://1drv.ms/f/c/3360ed9dce4da53c/IgCjgWX-kRTdSLrv2q9Wkqz2AY9AZMnLDFU8qgsRQdvg8Lg?e=nQPKXl) | **127.3 GiB** |
| [Event-based SLAM](#event-data) | `Event Data/` (4 archives) | [2](https://1drv.ms/f/c/3360ed9dce4da53c/IgCjgWX-kRTdSLrv2q9Wkqz2AY9AZMnLDFU8qgsRQdvg8Lg?e=nQPKXl) | **89.0 GB** |
| [Depth estimation](#depth-estimation) | `Depth Data/depth_datasets.zip` | [2](https://1drv.ms/f/c/3360ed9dce4da53c/IgCjgWX-kRTdSLrv2q9Wkqz2AY9AZMnLDFU8qgsRQdvg8Lg?e=nQPKXl) | **27.5 GB** |
| [Semantic segmentation](#semantic-segmentation) | `Segmentation/seg_datasets.zip` | [2](https://1drv.ms/f/c/3360ed9dce4da53c/IgCjgWX-kRTdSLrv2q9Wkqz2AY9AZMnLDFU8qgsRQdvg8Lg?e=nQPKXl) | **9.2 GB** |
| [Full-resolution vision](#camera-files-and-timestamps) | `Image Data/` and `Image Time/` for both sites | [2](https://1drv.ms/f/c/3360ed9dce4da53c/IgCjgWX-kRTdSLrv2q9Wkqz2AY9AZMnLDFU8qgsRQdvg8Lg?e=nQPKXl) | **970.7 GiB** |

## Dataset structure

This overview groups files by task and site. Folder nesting can vary by platform. For example, OneDrive groups all four event archives under `Event Data/`, while Baidu Netdisk groups them by site.

```text
NavSR Dataset/
├── Indoor Data/                  10 office sequences
│   ├── VLIO Data/                Cameras + LiDAR + IMU
│   ├── LIO Data/<MMDD>/          LiDAR + IMU
│   ├── Pose GT/                  Reference trajectories
│   ├── Image Data/               Full-resolution TIFF archives
│   ├── Image Time/               Exposure timestamps
│   └── Event Data/               Simulated stereo events
├── Outdoor Data/                 14 residential sequences
│   ├── VLIO Data/
│   ├── LIO Data/<MMDD>/
│   ├── Pose GT/
│   ├── Image Data/
│   ├── Image Time/
│   └── Event Data/
├── Calib Param/
│   ├── camera_intrinsics/
│   ├── imu_intrinsics/
│   └── extrinsics/
├── Config Files/<algorithm>/     Baseline settings
├── Depth Data/
│   └── depth_datasets.zip        RGB images + depth maps
└── Segmentation/
    └── seg_datasets.zip          RGB images + semantic masks
```

`<MMDD>` is the recording date. For example, on Baidu Netdisk the outdoor LIO bag for `O_1017_00` is `Outdoor Data/LIO Data/1017/1017_00_LIO.bag`.

<details>
<summary><strong>Inside the depth and segmentation ZIPs</strong></summary>

```text
depth_datasets/
├── train/
│   ├── left_images/
│   └── gt_depths/
└── test/
    ├── left_images/
    └── gt_depths/

seg_datasets/
├── images/
│   ├── training/
│   └── validation/
└── annotations/
    ├── training/
    └── validation/
```

The tree shows the main splits. Match each image to the identically named PNG in the corresponding label folder. See [depth estimation](#depth-estimation) and [semantic segmentation](#semantic-segmentation) for site-specific subsets.

</details>

## Navigation sequences

**Try one short outdoor run.** For `O_1017_00` (4 min 5 s), select `1017_00_VLIO.bag` (10.9 GiB) on OneDrive 1. On OneDrive 2, select the outdoor pose bag matching `1017_00` and `Calib Param/`. Alternatively, get all three from Baidu Netdisk. Use `/gt_poses` for reference poses and `/odom` for wheel odometry.

Sequence IDs use `I` for indoor and `O` for outdoor. Filenames may use `seiee` and `yulan`, respectively. Match the site and date/run code (e.g., `1017_00`) across products.

**All 24 sequences: 127.3 GiB for LIO or 653.6 GiB for VLIO.** Choose LIO if you do not need camera images. Use the suffix `*_LIO.bag` to exclude VLIO bags.

The separate image ZIP archives contain the original stereo RGB and grayscale frames at 1920 × 1200 (40 Hz). The VLIO bags contain downsampled streams at 960 × 600 (10 Hz).

| Site | Sequences | VLIO (GiB) | LIO (GiB) | Length (m) | Duration (s) | Frames (10 Hz) | Frames (40 Hz) | VLP-16 scans | AVIA scans |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Indoor | 10 | 266.8 | 52.9 | 6,301.8 | 5,259.5 | 49,819 | 199,267 | 53,271 | 51,941 |
| Outdoor | 14 | 386.8 | 74.4 | 9,634.7 | 7,792.5 | 72,818 | 291,250 | 79,224 | 77,630 |
| **Overall** | 24 | 653.6 | 127.3 | 15,936.5 | 13,052.0 | 122,637 | 490,517 | 132,495 | 129,571 |

<details>
<summary><strong>Indoor (SEIEE) - 10 sequences</strong></summary>

| Sequence | Start time | VLIO (GiB) | Length (m) | Duration (s) | Frames (10 Hz) | Frames (40 Hz) | VLP-16 scans | AVIA scans |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `I_1010_00` | 2022-10-10 21:28:30 | 24.3 | 530.8 | 481.7 | 4,539 | 18,155 | 4,886 | 4,868 |
| `I_1010_01` | 2022-10-10 21:39:03 | 25.0 | 579.8 | 499.2 | 4,625 | 18,499 | 5,083 | 5,099 |
| `I_1010_02` | 2022-10-10 21:50:28 | 26.3 | 615.6 | 516.5 | 4,890 | 19,559 | 5,237 | 5,189 |
| `I_1010_03` | 2022-10-10 22:01:18 | 41.7 | 923.8 | 808.2 | 7,815 | 31,260 | 8,119 | 8,101 |
| `I_1010_04` | 2022-10-10 22:18:25 | 13.8 | 316.9 | 280.9 | 2,552 | 10,208 | 2,893 | 2,833 |
| `I_1017_00` | 2022-10-17 15:22:55 | 15.5 | 349.5 | 326.9 | 2,857 | 11,427 | 3,321 | 2,995 |
| `I_1017_01` | 2022-10-17 15:30:03 | 16.7 | 407.2 | 335.7 | 3,102 | 12,408 | 3,479 | 3,217 |
| `I_1017_02` | 2022-10-17 15:37:44 | 45.0 | 1,106.1 | 869.2 | 8,450 | 33,798 | 8,725 | 8,512 |
| `I_1017_03` | 2022-10-17 15:53:54 | 27.0 | 680.2 | 531.1 | 5,079 | 20,313 | 5,368 | 5,153 |
| `I_1017_04` | 2022-10-17 16:08:37 | 31.5 | 791.9 | 610.1 | 5,910 | 23,640 | 6,160 | 5,974 |

</details>

<details>
<summary><strong>Outdoor (YULAN) - 14 sequences</strong></summary>

| Sequence | Start time | VLIO (GiB) | Length (m) | Duration (s) | Frames (10 Hz) | Frames (40 Hz) | VLP-16 scans | AVIA scans |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `O_1008_00` | 2022-10-08 13:33:21 | 25.9 | 665.8 | 511.4 | 4,886 | 19,542 | 5,172 | 5,337 |
| `O_1008_01` | 2022-10-08 14:08:31 | 36.6 | 952.1 | 721.5 | 6,913 | 27,652 | 7,308 | 7,242 |
| `O_1008_02` | 2022-10-08 14:22:57 | 36.3 | 932.4 | 710.9 | 6,861 | 27,444 | 7,161 | 7,183 |
| `O_1009_00` | 2022-10-09 14:58:41 | 34.1 | 835.6 | 709.1 | 6,384 | 25,534 | 7,100 | 7,235 |
| `O_1009_01` | 2022-10-09 15:13:13 | 39.7 | 977.1 | 778.9 | 7,509 | 30,033 | 7,864 | 7,891 |
| `O_1009_02` | 2022-10-09 15:51:44 | 39.6 | 945.9 | 788.0 | 7,451 | 29,802 | 7,955 | 7,917 |
| `O_1009_03` | 2022-10-09 16:16:37 | 37.9 | 911.1 | 744.1 | 7,173 | 28,691 | 7,494 | 7,483 |
| `O_1017_00` | 2022-10-17 11:38:18 | 10.9 | 266.9 | 244.6 | 2,012 | 8,047 | 2,710 | 2,212 |
| `O_1017_01` | 2022-10-17 11:44:17 | 18.6 | 465.8 | 387.7 | 3,494 | 13,973 | 3,962 | 3,688 |
| `O_1017_02` | 2022-10-17 11:52:32 | 22.8 | 545.6 | 465.8 | 4,273 | 17,090 | 4,764 | 4,670 |
| `O_1017_03` | 2022-10-17 12:02:55 | 25.3 | 637.2 | 514.5 | 4,772 | 19,085 | 5,234 | 4,935 |
| `O_1017_04` | 2022-10-17 12:19:53 | 20.8 | 532.2 | 419.6 | 3,899 | 15,595 | 4,311 | 4,227 |
| `O_1017_05` | 2022-10-17 12:37:26 | 15.8 | 400.9 | 340.8 | 2,964 | 11,856 | 3,486 | 3,243 |
| `O_1017_06` | 2022-10-17 12:45:07 | 22.5 | 566.1 | 455.6 | 4,227 | 16,906 | 4,703 | 4,367 |

</details>

<details>
<summary><strong>LIO, event and pose bag sizes by sequence</strong></summary>

A dash means the file size has not been verified. Check the download mirror for availability.

| Sequence | Conditions | LIO (GiB) | Event bag, unpacked (GB) | Pose (MB) |
| --- | --- | ---: | ---: | ---: |
| `I_1010_00` | Night, Low Light, Dark, Sharp Turn, Return Path | 4.8 | — | 0.7 |
| `I_1010_01` | Night, Low Light, Sharp Turn, Return Path | 5.1 | — | 0.7 |
| `I_1010_02` | Night, Low Light, Sharp Turn, Wheel Slippage | 5.3 | — | 0.7 |
| `I_1010_03` | Night, Low Light, Dark, Sharp Turn, Wheel Slippage | 8.2 | — | 1.1 |
| `I_1010_04` | Night, Low Light | 2.9 | 75.6 | 0.4 |
| `I_1017_00` | Afternoon, HDR, Sharp Turn, Wheel Slippage | 3.2 | 64.3 | 0.4 |
| `I_1017_01` | Afternoon, HDR, Dynamic | 3.4 | — | 0.5 |
| `I_1017_02` | Afternoon, Low Light, HDR, Sharp Turn | 8.7 | — | 1.2 |
| `I_1017_03` | Afternoon, Low Light, HDR, Sharp Turn, Return Path | 5.2 | — | 0.7 |
| `I_1017_04` | Afternoon, Low Light, HDR, Sharp Turn | 6.2 | — | 0.8 |
| `O_1008_00` | Afternoon, Sports Field | 5.0 | — | 0.5 |
| `O_1008_01` | Afternoon, HDR, Narrow Path | 6.9 | — | 1.0 |
| `O_1008_02` | Afternoon, HDR | 6.9 | — | 0.9 |
| `O_1009_00` | Afternoon, HDR, Sports Field, Sharp Turn | 6.7 | — | 1.0 |
| `O_1009_01` | Afternoon, Sports Field, Narrow Path | 7.5 | — | 1.1 |
| `O_1009_02` | Afternoon, Sports Field | 7.6 | — | 1.1 |
| `O_1009_03` | Afternoon, HDR, Narrow Path | 7.2 | — | 1.0 |
| `O_1017_00` | Noon, HDR, Crowd, Dynamic | 2.3 | 46.6 | 0.3 |
| `O_1017_01` | Noon, Crowd, Dynamic | 3.6 | — | 0.5 |
| `O_1017_02` | Noon, Crowd, Dynamic | 4.5 | 103.6 | 0.6 |
| `O_1017_03` | Noon, Crowd, Dynamic | 4.8 | — | 0.7 |
| `O_1017_04` | Noon, Crowd, Dynamic | 4.1 | — | 0.5 |
| `O_1017_05` | Noon, Sports Field | 3.1 | — | 0.4 |
| `O_1017_06` | Noon, Narrow Path, Sports Field | 4.4 | — | 0.6 |

</details>

### Supporting files

All supporting files are available on **OneDrive 2** and **Baidu Netdisk**. The site-specific paths below follow Baidu Netdisk.

| Product | Folder to select | Total size |
| --- | --- | ---: |
| Reference trajectories | `Indoor Data/Pose GT/` and `Outdoor Data/Pose GT/` | 17.5 MB · 24 bags |
| Exposure timestamps | `Indoor Data/Image Time/` and `Outdoor Data/Image Time/` | 17.7 MB · 48 TXT files |
| Sensor calibration | `Calib Param/` | 14.7 KB |
| Baseline settings | `Config Files/<algorithm>/` | 82.1 KB for all algorithms |

## Event data

Open **OneDrive 2 → Event Data** and select the archive for your sequence. The four compressed downloads total **89.0 GB**. The corresponding event bags occupy **290.1 GB** after extraction.

| Sequence | Archive | Download |
| --- | --- | ---: |
| `I_1010_04` | `seiee_1010_04_ESVIO.tar.gz` | 22.9 GB |
| `I_1017_00` | `seiee_1017_00_ESVIO.bag.gz` | 19.9 GB |
| `O_1017_00` | `yulan_1017_00_ESVIO.bag.gz` | 16.5 GB |
| `O_1017_02` | `yulan_1017_02_esvio.tar.gz` | 29.7 GB |

## Depth estimation

Download **`Depth Data/depth_datasets.zip` (27.5 GB)** from OneDrive 2 or Baidu Netdisk. After extraction, open the desired split and pair files in `left_images/` and `gt_depths/` by identical PNG names. The table shows extracted sizes for the selected files.

| Split | Approx. pairs | RGB | Labels | Extracted size |
| --- | ---: | ---: | ---: | ---: |
| `train` | 16.5k | 15.7 GB | 3.1 GB | **18.8 GB** |
| `test` | 7.9k | 7.7 GB | 1.5 GB | **9.2 GB** |
| `test_seiee` | 3.0k | 2.7 GB | 547.7 MB | **3.3 GB** |
| `test_yulan` | 4.9k | 5.0 GB | 965.5 MB | **5.9 GB** |

For the full depth dataset (about 24.4k pairs), select `train` and `test`. The two site-specific test folders are subsets of `test`. Choose one of them for indoor-only or outdoor-only evaluation.

## Semantic segmentation

Download **`Segmentation/seg_datasets.zip` (9.2 GB)** from OneDrive 2 or Baidu Netdisk. After extraction, select the same split under `images/` and `annotations/`. For example, pair `images/validation/<name>.png` with `annotations/validation/<name>.png`. The table shows extracted sizes for the selected files.

| Split | Approx. pairs | RGB | Labels | Extracted size |
| --- | ---: | ---: | ---: | ---: |
| `training` | 1.4k | 4.7 GB | 30.5 MB | **4.7 GB** |
| `validation` | 0.6k | 2.2 GB | 15.2 MB | **2.2 GB** |
| `validation_seiee` | 0.3k | 934.2 MB | 6.3 MB | **940.5 MB** |
| `validation_yulan` | 0.4k | 1.3 GB | 8.9 MB | **1.3 GB** |

For the full segmentation dataset (about 2.0k pairs), select `training` and `validation` in both folders. The two site-specific subsets are already included in `validation`.

## Camera files and timestamps

Select the original images and matching timestamps on OneDrive 2 or Baidu Netdisk. The paths below follow Baidu Netdisk.

| Image archive folder | Files | Download size |
| --- | ---: | ---: |
| `Indoor Data/Image Data/` | 41 | 327.0 GiB |
| `Outdoor Data/Image Data/` | 75 | 643.6 GiB |
| **Both sites** | **116** | **970.7 GiB** |

The total is calculated from unrounded byte counts. Including the 48 timestamp files (17.7 MB) gives the same 970.7 GiB at one decimal place.

| Input | Resolution | Rate | Timestamp |
| --- | --- | --- | --- |
| Original TIFF frames in ZIP archives | 1920 × 1200 | 40 Hz | `*_exposed_stamp.txt`, one timestamp in seconds per line |
| VLIO bag images | 960 × 600 | 10 Hz | ROS image header |
| Simulated stereo events | 960 × 600 | Asynchronous | Individual event timestamp |

Match the camera and acquisition time across products. The TIFF and bag frame numbers differ because the bag images are downsampled.

## File reference

<details>
<summary><strong>ROS topics and message types</strong></summary>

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
| `/gt_poses` | `geometry_msgs/PoseStamped` | See bag | Reference poses |

Check `sensor_msgs/Image.encoding` before decoding pixels. Livox point clouds use a custom message type. For event streams, use the timestamp of each event rather than the packet arrival time.

</details>

<details>
<summary><strong>Calibration parameters</strong></summary>

| File group | Parameters to check | Application |
| --- | --- | --- |
| Camera intrinsics | Image size, focal lengths, principal point and distortion model | Select the camera and resolution used by the input image. |
| IMU intrinsics | Noise and bias parameters for the selected IMU | Keep Xsens and Livox parameters separate. |
| Extrinsics | Source and destination frames, rotation and translation | Verify transform direction before composing or inverting transforms. |
| Algorithm configurations | Topic names, paths, frames and sensor settings | Adjust local paths and compare the configured topics with the bag inventory. |

Camera YAML files use `dalsa_{rgb,gray}{0,1}.yaml` and the `_down.yaml` variants. IMU files include `bmi088_imu_param.yaml` and `xsens_imu_param.yaml`. See `calib_chain.yaml` and `seq_extrinsics.yaml` for extrinsics.

The four physical cameras have distinct intrinsics and viewpoints. For depth projection, use the left RGB camera model and verify that the extrinsic transform maps points from the LiDAR frame into that camera frame.

</details>

<details>
<summary><strong>Annotation formats and evaluation notes</strong></summary>

**Poses.** Each `gt_*_qnew.bag` stores 6-DoF poses as `geometry_msgs/PoseStamped`. Verify the tracked frame and transform direction before comparing trajectories.

**Depth.** Sampled labels are 960 × 600 grayscale PNGs (8-bit). Preserve stored values and verify scale and invalid-pixel codes before computing metric errors. Reference depth uses 11 LiDAR frames, including five future frames. Motion near object boundaries can introduce errors.

**Segmentation.** Sampled masks are 1920 × 1200 grayscale PNGs (8-bit). Keep integer class IDs and resize with nearest-neighbor interpolation. The 13 broad categories are building, door, ground, obstacle, other, person, rider, sign, sky, vegetation, vehicle, wall and window. This list is alphabetical. Confirm the ID mapping before scoring.

</details>

<details>
<summary><strong>Download size coverage</strong></summary>

The Baidu Netdisk folder contains 292 files across 120 folders totaling 2,133,853,816,112 bytes (2.13 TB). Baidu Netdisk displays this as 1.94 TB using binary units. Allow additional space to extract the archives.

The 24 VLIO bags total **653.6 GiB** (Table 4). The 24 LIO bags total **127.3 GiB**. The full-resolution image archives total **970.7 GiB**. The OneDrive event archives total **89.0 GB** compressed and **290.1 GB** unpacked.

VLIO, LIO and image archive sizes use GiB (1,073,741,824 bytes). The LIO totals use the two-decimal sizes shown on Baidu Netdisk before rounding to one decimal place. Other sizes use decimal GB, MB and KB.

</details>

## Privacy, licensing and feedback

The original recordings contain unmasked faces and vehicle plates. Consent for public distribution is undocumented in the release materials. Please avoid identifying individuals and obscure recognizable faces and readable plates before sharing images or videos. Send privacy concerns or removal requests privately to [the corresponding author](mailto:lyzrose@sjtu.edu.cn) with the sequence, camera and timestamp.

NavSR is distributed under the [NavSR Dataset License v1.0](LICENSE). Please cite the NavSR paper and record the download date and file checksums. Report annotation errors through [GitHub Issues](https://github.com/robot-pesg/NavSR/issues) with the sequence ID, file path, frame or timestamp and expected correction. Keep identifiable imagery out of public reports.
