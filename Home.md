## Mandelbrot Set Fractal Generator
**By Matthew Mayor and Christopher Bond**

---

### Low-level Description:
The objective of this project was to create a hardware-based Mandelbrot Set fractal generator using Verilog, deployed on a Cyclone V FPGA. The system calculates and renders fractals on a VGA display, offering interactive controls for zooming and panning.

The fractal computation is performed using a modular design, with separate components for arithmetic calculations, user interface management, and VGA signal generation. The fractal points are computed iteratively based on the formula:

\ z_{n+1} = z_{n}^2 + c \

Where \( z \) and \( c \) are complex numbers, represented in fixed-point 10.22 format. This format provides 10 bits for the integer part and 22 bits for the fractional part, ensuring precision for fractal calculations.

The VGA display logic, based on the University of Toronto’s VGA core, outputs at a resolution of 320x240. Colors are determined by the number of iterations required for points to “escape” the Mandelbrot Set, creating a visually engaging gradient effect.

---

### Basics:
This implementation uses a modular design approach to simplify debugging and future enhancements. The components are split as follows:

1. **Fractal Generator**:
   - Calculates the Mandelbrot Set points using fixed-point arithmetic.
   - Handles iteration counts and escape conditions for each pixel.

2. **VGA Display**:
   - Outputs fractal visuals to a monitor at 320x240 resolution.
   - Maps iteration counts to predefined colors.

3. **User Interface**:
   - Provides controls for zoom, panning, and resetting the fractal view.

The system ensures precision and performance using hardware-optimized multipliers and registers for fixed-point calculations. The design is versatile and could be adapted to other FPGA platforms.

---

### Our Program:
The program implements the Mandelbrot Set fractal generator and offers the following features:

1. **Zooming and Panning**:
   - Users can zoom into specific regions of the fractal using switches \(SW[2:0]\).
   - Panning is achieved by adjusting horizontal and vertical offsets with switches \(SW[5:3] \) and \(SW[8:6] \), respectively.

2. **Reset Functionality**:
   - Pressing \(KEY[3]) resets the fractal view to its default zoom level and coordinates.

3. **Real-time Rendering**:
   - The fractal is rendered pixel-by-pixel on the VGA display.
   - Iteration counts determine pixel colors, with a gradient effect based on escape time.

4. **Color Mapping**:
   - The color of each pixel corresponds to the number of iterations required for divergence:
     - Iterations < 5: Black.
     - Iterations 5–7: Blue.
     - Iterations 8–12: Green.
     - Iterations 13–24: Cyan.
     - Iterations > 24: White.

---

### Problems and Solutions:
1. **Precision in Fixed-Point Calculations**:
   - Initial calculations suffered from rounding errors due to limited precision.
   - Solution: Expanded to a 10.22 fixed-point format, ensuring higher accuracy in fractal computation.

2. **Screen Tearing**:
   - During rapid updates, pixels were drawn mid-refresh, causing visible tearing.
   - Solution: Synchronization with the VGA vertical sync signal ensured smooth rendering.

3. **Hardware Resource Utilization**:
   - High-resolution rendering stressed the FPGA’s resources.
   - Solution: Implemented efficient arithmetic units and memory compression techniques to optimize resource usage.

---

### Background:
The Mandelbrot Set is a well-known fractal, defined mathematically by iterative calculations. It exhibits self-similar structures and infinite detail. Our project aims to harness FPGA hardware to visualize this complexity.

This implementation leverages fixed-point arithmetic for efficient computation on hardware, as floating-point units are resource-intensive on FPGAs. The VGA display integration enables users to interact with and explore the fractal.

---

### Useful Tags for Understanding:
**Fixed-point Arithmetic**: Ensures precise fractal calculations using 10.22 format.

**VGA Core**: Facilitates rendering by translating pixel data into VGA signals.

**State Machine**: Manages the computation flow, ensuring efficient resource use.

---

### Protocols and Technologies Used:
**VGA Signal Generation**: Configured to 320x240 resolution with 60Hz refresh rate.

**Fixed-point Arithmetic**: Used for precise calculations of fractal points.

**Switch-based Controls**: Simple hardware interface for user interaction.

---

### Videos and Pictures:
- [Video of the Mandelbrot Generator in Action](https://example.com/mandelbrot-demo)
- [Detailed Setup and Rendering Process](https://example.com/mandelbrot-setup)

---

### Citations

- VGA Core: http://www.eecg.utoronto.ca/~jayar/ece241_06F/vga/vga-download.html  
  Used as the core for generating VGA signals in our implementation.

- Debugging VGA Signals: https://blog.waynejohnson.net/doku.php/generating_vga_with_an_fpga  
  Provided critical debugging techniques and adjustments for stable VGA output.

- Mandelbrot Implementation (Part 1): https://somuch.guru/2020/08/25/mandelbrot-on-fpga-1/  
  Key resource for understanding the basics of implementing the Mandelbrot Set on FPGA.

- Mandelbrot Implementation (Part 2): https://somuch.guru/2020/12/31/mandelbrot-on-fpga-2/  
  Detailed explanation of advanced techniques for fractal optimization.

- Example Verilog Implementation: https://github.com/FSXAC/FPGAMandelbrot  
  Primary reference for understanding efficient fractal rendering in Verilog.

- Alternative Fractal Designs: https://github.com/nobotro/fpga_mandelbrot_fractal  
  Used to compare and improve our fractal implementation.

- FPGA-Based Fractals Overview: https://rosinsmoke.wordpress.com/2019/03/03/fpgas-for-fractals/  
  Provided a high-level understanding of FPGA applications for fractals.

- General Resources and References: https://quora.com/How-do-you-design-and-build-an-FPGA-Mandelbrot-fractal-generator  
  Directed us to useful repositories and related information.

- Comparison GitHub Repository: https://github.com/andrewsil1/MandelViewer  
  Used to evaluate alternative rendering techniques.

- VHDL Mandelbrot Example: https://hackaday.com/2018/12/09/fpga-used-vhdl-for-fractals/  
  Highlighted challenges and solutions in VHDL implementations.

- Advanced VHDL Design: https://github.com/ttsiodras/MandelbrotInVHDL  
  Provided insights into VHDL-based fractal generation.


