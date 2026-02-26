# Avateering-XNA

Kinect-based avatar animation system built with Microsoft XNA and Kinect SDK.

## Description

Real-time avatar animation using Kinect skeletal tracking. Maps player movements to 3D avatars with depth and skeleton stream rendering.

## Features

- Real-time skeletal tracking
- Avatar animation mapping
- Depth stream visualization
- Skeleton stream rendering
- 3D coordinate cross visualization
- Grid rendering

## Tech Stack

- C# / .NET
- Microsoft XNA Framework
- Kinect SDK
- Visual Studio

## Project Structure

```
Avateering-XNA/
├── Avateering/           # Main game application
│   ├── AvatarAnimator.cs      # Avatar animation logic
│   ├── AvateeringXNA.cs       # Main game class
│   ├── DepthStreamRenderer.cs # Depth camera rendering
│   └── SkeletonStreamRenderer.cs # Skeleton visualization
├── SkinnedModel/         # 3D model handling
└── SkinnedModelPipeline/ # Content pipeline
```

## Build

Open `Avateering-XNA.sln` in Visual Studio with XNA Game Studio installed.

## Requirements

- Xbox 360 Kinect or Kinect for Windows
- XNA Game Studio 4.0
- Kinect for Windows SDK

## License

Copyright (c) CANN.ON.AI
