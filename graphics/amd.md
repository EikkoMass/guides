# AMD
> Some packages require multilib

## Installation

If yours case are an AMD CPU and GPU (Radeon series), install everything below.

### Common Cases
In the case of a AMD CPU, the mesa drivers would be enough to fill the requirements
```
sudo pacman -S lib32-mesa mesa mesa-utils
```

### Vulkan Support
```
sudo pacman -S lib32-vulkan-icd-loader vulkan-icd-loader lib32-vulkan-mesa-implicit-layers vulkan-mesa-implicit-layers vulkan-tools
```

#### Development
```
sudo pacman -S vulkan-devel
```

### GPU

In the case of a Radeon GPU
```
sudo pacman -S lib32-vulkan-radeon vulkan-radeon linux-firmware-amdgpu xf86-video-amdgpu
```
