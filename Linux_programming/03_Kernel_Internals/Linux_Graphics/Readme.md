## 1. Base theory and concepts about graphics
    - color/image representation,layout,format,pixel drawing/operations,
## 2. hardware aspect
    - fixed function hw (circuit,HDL,FPGA/ASIC/SOC,fixed point airthmetic,low clockrate /power)[Display Engines(queue/fifo)] 
    - programmable hw (sw,source code,DSP/GPUs(hardware accelerators),Fixed/floating point,high power consumption,memory)[TI TMS340 DSP]
    
    - framebuffer store pixel data, in system memory or deticated memory

    - render hardware,video oriented hw
    - different devices connected to make a pipeline ,Source-feed pixels(camera),Sink- grap pixel data(display)
    - display device (OLED,CRT,Plasma etc..) display interfaces (HDMI,VGA)

    - GPU architecture and techniques

## 3. Software aspect:
    - kernel handles clock,memory mgmt etc... and exposes feature of hw to userspace
    - kernel involved in 
        - display: framebuffer to encoder ,DRM,TTY
        - render:GPU/2D accelerators - input: mouse,keyborad,other devices
    - userspace involved 
        - display server: in charge of coordinating b/n applications,libraries
        - wayland ,mesa 3d
     