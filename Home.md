## Mandelbrot Set Fractal Generator
**By Matthew Mayor and Christopher Bond**

---

### Low-level Description:
The goal of this project was to make a hardware-based Mandelbrot Set fractal generator using Verilog, deployed on a DE1-SoC FPGA. The system calculates and renders fractals on a VGA display, with controls for zooming and adjustment.

The fractal computation is performed using arithmetic calculations. The fractal points are computed iteratively based on the formula:

z_{n+1} = z_{n}^2 + c

Where \( z \) and \( c \) are complex numbers, represented in fixed-point 10.22 format. This format provides 10 bits for the integer part and 22 bits for the fractional part.

The VGA display logic, based on the University of Toronto’s VGA core, outputs at a resolution of 320x240. Colors are determined by the number of iterations required for points to “escape” the Mandelbrot Set, creating a gradient effect.

---

### Basics:
The components are split as follows:
**Fractal Generator**:
Calculates the Mandelbrot Set points using fixed-point arithmetic.
Handles iteration counts and escape conditions for each pixel.

**VGA Display**:
Outputs fractal visuals to a monitor at 320x240 resolution.
Maps iteration counts to predefined colors.

**User Interface**:
Provides controls for zoom, panning, and resetting the fractal view.

---

### Our Program:
Mandelbrot Set fractal generator and has the following user controls:

**Zooming and Panning**:
Users can zoom into specific regions of the fractal using switches \(SW[2:0]\) (7 combinations 3b'000 - 3b'111).
Panning is achieved by adjusting horizontal and vertical offsets with switches \(SW[5:3] \) and \(SW[8:6] \) (7 combinations 3b'000 - 3b'111).

**Reset Functionality**:
Pressing \(KEY[3]) regenerates the fractal based on current offsets and zoom values.

**Rendering**:
The fractal is rendered pixel-by-pixel on the VGA display.
Iteration counts determine pixel colors, with a gradient effect based on escape time.

**Color Mapping**:
The color of each pixel corresponds to the number of iterations:
  Iterations < 5: Black.
  Iterations 5–7: Blue.
  Iterations 8–12: Green.
  Iterations 13–24: Cyan.
  Iterations > 24: White.

---

A lot of the example code we found online was written in System Verilog, but I have never seen System Verilog or know how it works. Since we had no experience with System Verilog, it was somewhat hard to understand what was going on and how. We looked up comparison guides and general System Verilog documentation to refer to when looking at commands.

Another issue we had was the display didn’t show anything at all first couple of tries. Found out that the VGA synchronization signals were not correctly configured and the monitor's inability to detect the signal. After making sure the synchronization parameters to match the VGA protocol specifications, we got a display.

Instead of the Mandelbrot fractal, the screen displayed the "eye of Sauron". We had an issue with our fixed-point arithmetic and had scaling errors causing iterations to make circles instead of a fractal. Changed the scaling constants and step sizes until the fractal appeared.

Even after solving the other issues, the fractal displayed occasional tearing and random pixels due to updates happening during the refresh.  
*What We Tried:*  
Adding delays to prevent updates during active refresh periods. (sorta worked but ended up breaking and overall made more issues) 
Adjusting the VGA timing parameters.  (broke worse)

overall if you just press key3, it should work. Reset till it goes away.

Coolest issues we had generating:

Eye of Sauron
![IMG_20241213_113107 (1)](https://github.com/user-attachments/assets/39a56552-994d-490d-a5f7-4f7e17f2c1d2)

Screen tearing
![IMG_20241213_113107](https://github.com/user-attachments/assets/ae662c08-6f32-48d1-a125-8d3215534d43)

---

### Background:
The Mandelbrot Set is a well-known fractal, defined mathematically by iterative calculations. It exhibits self-similar structures and infinite detail.

This program uses fixed-point arithmetic for efficient computation on hardware, as floating-points are resource-intensive on FPGAs. The DE1-Soc doesn't have any dedicated floating-point hardware (that I found looking online). The board has DSP blocks that are made for fixed-point operations. While you can do floating-point it would take up more logic elements and overall be a bad idea on the DE1. 

The VGA display enables users to move and regenerate the fractal.

---

### Useful Tags for Mandelbrot:

**Fixed-point Representation (`10.22` format)**: Used for fractal calculations, dividing 32 bits into 10 integer bits and 22 fractional bits to represent real and imaginary parts with precision.

**`SCALE_FACTOR_*` Parameters**: Defines scaling values for zoom (`SCALE_FACTOR_STEP_X` and `SCALE_FACTOR_STEP_Y`) and height scaling (`SCALE_FACTOR_075`).

**Fractal Bounds (`xmin`, `xmax`, `ymin`, `ymax`)**: Determines the visible range of the complex plane based on zoom and offsets.

**Zoom Level (`zoom_level`)**: Adjusts the scale of the fractal view, with pre-defined width values for each zoom level.

**Offset Levels (`h_offset_level`, `v_offset_level`)**: Configures horizontal and vertical offsets to pan the fractal view.

**Iteration Limit (`iterations`)**: Sets the maximum number of iterations for the Mandelbrot calculation per pixel.

**Escape Radius (`max_distance`)**: Defines the threshold \(|z|^2 > 16\) to determine whether a point escapes the Mandelbrot Set.

**Color Mapping (`vga_colour`)**: Assigns colors to pixels based on the number of iterations before escape, creating a gradient effect.

**State Machine (`state` module)**: Manages the computation flow through states like initialization, iteration, and plotting.

**Registers (`REG_*`)**: Store intermediate values for \(a\), \(b\), and iteration count (\(n\)) during calculations.

---

#### Key Components:

**VGA (Core from University of Toronto)**: Handles VGA signal generation, sync, and pixel rendering for 320x240 resolution at 60Hz refresh rate.  

**Fixed-Point Arithmetic (10.22 Format)**: Used for fractal calculations, splitting 32-bit numbers into 10 integer and 22 fractional bits.  

**Fractal Generator**: Computes the Mandelbrot iteration \(z_{n+1} = z_{n}^2 + c\) to determine whether each pixel is part of the Mandelbrot Set or escapes.  

---

### Videos and Pictures:
Video of the Mandelbrot Generator: https://youtube.com/shorts/O06DklgDeBc?feature=share

Final display (didn't use anything past red. looked bad)
![VID_20241212_103231259_exported_13442](https://github.com/user-attachments/assets/8da0a9e2-6b52-450e-aed8-7cb7c46cdf4f)

Playing with the output colors
![IMG_20241213_113108 (4)](https://github.com/user-attachments/assets/4fb6e9cb-21c9-45e5-9538-71e0232c07fa)

---

### Citations

VGA Core: http://www.eecg.utoronto.ca/~jayar/ece241_06F/vga/vga-download.html  
Used as the core for generating VGA signals in our implementation.

Debugging VGA Signals: https://blog.waynejohnson.net/doku.php/generating_vga_with_an_fpga  
Provided critical debugging techniques and adjustments for stable VGA output.

Mandelbrot Implementation (Part 1): https://somuch.guru/2020/08/25/mandelbrot-on-fpga-1/  
Resource for understanding and implementing the Mandelbrot Set on FPGA.

Mandelbrot Implementation (Part 2): https://somuch.guru/2020/12/31/mandelbrot-on-fpga-2/  
Resource for understanding and implementing the Mandelbrot Set on FPGA.

Example SystemVerilog Implementation: https://github.com/FSXAC/FPGAMandelbrot  
Primary reference for understanding fractal rendering.

Alternative Fractal Designs: https://github.com/nobotro/fpga_mandelbrot_fractal  
Secondary reference for understanding fractal rendering.

FPGA-Based Fractals Overview: https://rosinsmoke.wordpress.com/2019/03/03/fpgas-for-fractals/  
Provided some understanding of FPGA applications for fractals.

General Resources and References: https://quora.com/How-do-you-design-and-build-an-FPGA-Mandelbrot-fractal-generator  
Led me to a GitHub project on fractals (wasn't all that informative).

Comparison GitHub Repository: https://github.com/andrewsil1/MandelViewer  
Provided another example of fractal generation.

VHDL Mandelbrot Example: https://hackaday.com/2018/12/09/fpga-used-vhdl-for-fractals/  
Led me to a GitHub project on fractals (wasn't all that informative). Came with an example.

Advanced VHDL Design: https://github.com/ttsiodras/MandelbrotInVHDL  
Provided another example of fractal generation.


