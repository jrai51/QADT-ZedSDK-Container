# Night Fury · Landing pad perception

**Queen’s Aerospace Design Team · September 2023 – May 2024**

I developed the vision pipeline for landing pad detection and 3D localization on Night Fury, the Queen’s Aerospace Design Team’s 2024 electric vertical takeoff and landing (eVTOL) aircraft. This repository documents the Jetson deployment experiment.

![Conceptual diagram showing how the detector and stereo depth provide a 3D landing pad position](docs/landing-perception.svg)

## My contribution

I trained a YOLOv5s detector from scratch on roughly 7,000 images. I integrated the detector with a Stereolabs ZED stereo camera for 3D localization and worked on deploying the pipeline on an NVIDIA Jetson with Docker and TensorRT.

| Detector evaluation | Result |
| --- | ---: |
| Validation images | 3,521 |
| mAP@0.5 | 0.95 |
| mAP@0.5:0.95 | 0.76 |
| Inference time on an NVIDIA T4 | ~7 ms per image |

The 7 ms measurement covers detection on a T4. End-to-end Jetson latency is a separate measurement.

## What’s in this repository

While building a TensorRT engine, we ran into a GPU memory limit on the Jetson. I explored whether a container could make the build environment easier to reproduce across machines while keeping the ZED SDK and JetPack dependencies together.

- [Dockerfile](Dockerfile) starts from the Stereolabs JetPack 5.1.2 development image and stages the C++ detector files.
- [Detector integrations](custom_detector/) include C++ and Python examples for the ZED SDK.
- [PyTorch weights](best.pt) and [ONNX export](best.onnx) are available in the repository. The Dockerfile copies the PyTorch weights into the image.

The aircraft’s flight controller and the full landing system are outside the scope of this repository.

## Container experiment

The Dockerfile targets Linux on ARM64. An x86 host needs ARM64 emulation for the build steps. See the [Stereolabs ARM container guide](https://www.stereolabs.com/docs/docker/building-arm-container-on-x86). Emulating the CPU architecture alone does not establish GPU compatibility.

From the repository root, on a Docker host configured for ARM64 builds, the intended workflow is

```bash
docker build --platform linux/arm64 -t qadt-zed .
docker run --rm -it --platform linux/arm64 qadt-zed /bin/bash
```

Inside the container, configure the C++ project with CMake.

```bash
cd /app/tensor_rt/build
cmake ..
```

These commands cover container setup and CMake configuration. Running inference also requires compatible hardware, drivers and a TensorRT engine for the target.

## Aircraft and competition

At the 2024 AEAC student competition, QADT placed **first in Prototype Realism** and **second in Pitch Presentation**.

- [QADT competition recap](https://www.linkedin.com/posts/qadt_in-may-2024-queens-aerospace-design-team-activity-7222039850588196864-pz-Y)
- [Runway photograph](https://danielchenportfolio.com/assets/qadt-night-fury-runway.jpg) and [aircraft CAD rendering](https://danielchenportfolio.com/assets/qadt-night-fury-cad.jpg) from [Daniel Chen’s portfolio](https://danielchenportfolio.com/)
